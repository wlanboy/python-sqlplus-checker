# Prüfregeln des sqlplus-checker

Dieser Katalog beschreibt jede Regel, die `main.py` auf ein SQL-Skript anwendet. Zu jeder Regel steht hier, was der Checker prüft, warum das für SQL*Plus wichtig ist und welche Beispieldatei unter `scripts/bad/` und `scripts/good/` dazu gehört.

## Überblick

Der Checker liest jede Datei als Bytes, prüft zuerst Kodierung und Zeilenenden und durchsucht danach alle Zeilen nach Einstellungen auf Dateiebene. Anschließend läuft er Zeile für Zeile durch das Skript und unterscheidet dabei zwischen SQL-Modus und PL/SQL-Modus. Er verbindet sich nie mit einer Datenbank.

Fehler (`ERROR`) führen zum Exit-Code 1. Warnungen (`WARNING`) ändern den Exit-Code nicht und lassen sich mit `--no-warnings` ausblenden. Meldungen ohne Zeilennummer beziehen sich auf die ganze Datei.

| Nr. | Regel | Stufe | Negativbeispiel | Gegenbeispiel |
| --- | --- | --- | --- | --- |
| 1 | Datei nicht lesbar | ERROR | keins | keins |
| 2 | Windows-Zeilenenden (CRLF) | ERROR | keins | jede Datei in `good/` |
| 3 | UTF-8 mit BOM | ERROR | keins | jede Datei in `good/` |
| 4 | Kein gültiges UTF-8 | ERROR | keins | jede Datei in `good/` |
| 5 | PL/SQL-Block ohne `/` | ERROR | `bad_missing_slash_*.sql` | `compliant_procedure.sql` und weitere |
| 6 | Leerzeile im PL/SQL-Block | ERROR | `bad_empty_line_in_plsql.sql` | keins |
| 7 | SQL-Statement ohne `;` | ERROR | `bad_missing_semicolon_*.sql` | `compliant_select.sql`, `compliant_dml.sql` |
| 8 | `&` ohne `SET DEFINE OFF` | ERROR | `bad_ampersand_no_define_off.sql` | keins |
| 9 | Fehlendes `WHENEVER SQLERROR EXIT` | WARNING | `bad_missing_whenever.sql` | jede Datei in `good/` |
| 10 | Fehlendes `SET DEFINE OFF` | WARNING | `bad_missing_define_off.sql` | jede Datei in `good/` |
| 11 | Fehlendes `SET SQLBLANKLINES ON` | WARNING | `bad_empty_line_in_plsql.sql` | jede Datei in `good/` |
| 12 | Fehlendes `SET SERVEROUTPUT ON` | WARNING | keins | jede Datei in `good/` |
| 13 | Fehlendes `SPOOL` | WARNING | keins | jede Datei in `good/` |
| 14 | Fehlendes `EXIT` | WARNING | keins | jede Datei in `good/` |
| 15 | DML ohne `COMMIT` oder `ROLLBACK` | WARNING | `bad_no_commit.sql`, `bad_no_commit_merge.sql` | `compliant_dml.sql` |
| 16 | Absoluter Pfad in `@`- oder `@@`-Aufruf | WARNING | `bad_absolute_path.sql` | keins |
| 17 | Nicht-ASCII-Zeichen in Kommentaren | WARNING | keins | keins |
| 18 | Reserviertes Keyword als Alias | WARNING | `bad_reserved_keyword_alias.sql` | keins |

Die Nummern dienen nur der Orientierung in diesem Dokument. Der Checker selbst gibt keine Regelnummern aus, sondern nur Stufe, Zeile und Meldungstext.

## Fehler

### 1. Datei nicht lesbar

Kann der Checker eine Datei nicht lesen, meldet er `Cannot read file` mit der Fehlermeldung des Betriebssystems und prüft die Datei nicht weiter. Eine leere Datei erzeugt keine Meldung.

### 2. Windows-Zeilenenden (CRLF)

Enthält die Datei irgendwo die Bytefolge `\r\n`, meldet der Checker einen Fehler auf Dateiebene. Laut README erwartet SQL*Plus unter Linux LF als Zeilenende, die Meldung verlangt deshalb die Umwandlung vor dem Deployment. Unter `scripts/bad/` gibt es dafür keine Beispieldatei, die Tests in `test_main.py` (Klasse `TestEncoding`) erzeugen den Fall selbst.

### 3. UTF-8 mit BOM

Beginnt die Datei mit den Bytes `EF BB BF`, meldet der Checker einen Fehler. Die Regel verlangt UTF-8 ohne BOM, weil SQL*Plus die Datei laut Meldungstext sonst ablehnen kann. Der Checker entfernt die drei Bytes danach und prüft den Rest der Datei normal weiter.

### 4. Kein gültiges UTF-8

Lässt sich die Datei nicht als UTF-8 dekodieren, meldet der Checker einen Fehler mit der Position des ungültigen Bytes. Alle weiteren Prüfungen entfallen dann für diese Datei, die Meldung ist also die einzige.

### 5. PL/SQL-Block ohne abschließenden Slash

Der Checker wechselt in den PL/SQL-Modus, sobald eine Zeile mit einem dieser Anfänge beginnt:

- `CREATE [OR REPLACE] [EDITIONABLE | NONEDITIONABLE]` gefolgt von `PROCEDURE`, `FUNCTION`, `PACKAGE`, `PACKAGE BODY`, `TRIGGER`, `TYPE` oder `TYPE BODY`,
- `DECLARE`,
- `BEGIN`.

Der PL/SQL-Modus endet erst bei einer Zeile, die nur aus `/` besteht (Leerzeichen davor und danach sind erlaubt). Ist der Block am Dateiende noch offen, meldet der Checker einen Fehler in der Zeile, in der der Block begonnen hat.

In SQL*Plus beendet das Semikolon nach `END` den PL/SQL-Block nicht. Erst der Slash in einer eigenen Zeile schickt den Block an die Datenbank. Fehlt er, führt SQL*Plus den Block nicht aus, und die folgenden Zeilen landen ebenfalls im Puffer.

Der Checker verhält sich genauso. Alles nach einem offenen Block zählt zum Block, auch ein zweites `CREATE` und Befehle wie `SPOOL OFF`. Deshalb meldet er bei mehreren Blöcken ohne Slash nur den ersten offenen Block.

Negativbeispiele sind `scripts/bad/bad_missing_slash_procedure.sql`, `bad_missing_slash_function.sql`, `bad_missing_slash_trigger.sql` und `bad_missing_slash_multi_block.sql`. In der letzten Datei hat der erste Block einen Slash, der zweite nicht. Korrekte Gegenbeispiele sind `scripts/good/compliant_procedure.sql`, `compliant_multi_block.sql`, `compliant_package_spec.sql`, `compliant_package_body.sql` und `compliant_type_body.sql`.

### 6. Leerzeile in einem PL/SQL-Block

Steht im PL/SQL-Modus eine leere Zeile (oder eine Zeile nur mit Leerzeichen), meldet der Checker einen Fehler in dieser Zeile. Das gilt nur, wenn die Datei nirgends `SET SQLBLANKLINES ON` enthält.

Der Checker begründet die Regel mit dem SQL*Plus-Standardwert `SQLBLANKLINES OFF`. Laut README und Meldungstext bricht SQL*Plus den Block bei einer Leerzeile vorzeitig ab. Mit `SET SQLBLANKLINES ON` behandelt SQL*Plus Leerzeilen als Teil des Befehls.

Das Negativbeispiel ist `scripts/bad/bad_empty_line_in_plsql.sql`. Ein Gegenbeispiel mit Leerzeile im Block und gesetztem `SQLBLANKLINES ON` gibt es unter `scripts/good/` nicht, der Test `test_empty_line_in_plsql_with_sqlblanklines_on_is_ok` deckt den Fall ab.

### 7. SQL-Statement ohne Semikolon

Im SQL-Modus beginnt ein neues Statement, wenn eine Zeile mit einem dieser Schlüsselwörter anfängt:

- `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`,
- `CREATE TABLE` (auch `GLOBAL TEMPORARY`), `CREATE INDEX` (auch `UNIQUE` und `BITMAP`), `CREATE VIEW` (auch `MATERIALIZED`), `CREATE SEQUENCE`, `CREATE SYNONYM`, `CREATE DATABASE LINK` (auch `PUBLIC`),
- `ALTER TABLE`, `ALTER INDEX`, `ALTER SEQUENCE`, `ALTER SESSION`, `ALTER SYSTEM`,
- `DROP` mit `TABLE`, `INDEX`, `SEQUENCE`, `VIEW`, `SYNONYM`, `PROCEDURE`, `FUNCTION`, `PACKAGE`, `TRIGGER` oder `TYPE`,
- `TRUNCATE`, `GRANT`, `REVOKE`, `COMMENT ON`, `ANALYZE`, `COMMIT`, `ROLLBACK`.

Das Statement gilt als abgeschlossen, sobald in seiner ersten oder einer folgenden Zeile ein `;` steht (Zeilenkommentare mit `--` zählen nicht). Beginnt vorher ein neues Statement, ein PL/SQL-Block oder ein SQL*Plus-Befehl, oder endet die Datei, meldet der Checker einen Fehler in der Startzeile des offenen Statements. Als SQL*Plus-Befehle erkennt er `SET`, `SPOOL`, `EXIT`, `QUIT`, `WHENEVER`, `CONNECT`, `DISCONNECT`, `PROMPT`, `PAUSE`, `ACCEPT`, `HOST`, `REMARK`, `REM`, `SHOW`, `VARIABLE`, `VAR`, `EXECUTE`, `EXEC`, `DEFINE`, `COLUMN`, `COL`, `BREAK`, `COMPUTE`, `CLEAR`, `TTITLE` und `BTITLE`.

SQL*Plus führt ein SQL-Statement erst aus, wenn es mit `;` (oder einem `/` in einer eigenen Zeile) abgeschlossen ist. Ohne Abschluss hängt SQL*Plus die nächste Zeile an dasselbe Statement an, und die Datenbank erhält einen ungültigen Befehl. In `bad_missing_semicolon_dml.sql` würde SQL*Plus zum Beispiel `INSERT ... VALUES (1) COMMIT` als ein Statement an die Datenbank schicken.

Negativbeispiele sind `scripts/bad/bad_missing_semicolon_select.sql` (mehrzeiliges `SELECT`, danach folgt `SPOOL OFF`) und `bad_missing_semicolon_dml.sql` (`INSERT` ohne `;`, danach `COMMIT;`). Die korrekten Gegenbeispiele sind `scripts/good/compliant_select.sql` und `compliant_dml.sql`.

### 8. Ampersand ohne SET DEFINE OFF

Enthält die Datei nirgends `SET DEFINE OFF`, meldet der Checker jede Zeile als Fehler, in der ein `&` vor einem eventuellen `--`-Kommentar steht. Die Prüfung läuft im SQL- und im PL/SQL-Modus und erfasst auch `&` innerhalb von Zeichenkettenliteralen.

SQL*Plus behandelt `&name` standardmäßig als Substitutionsvariable. Ist die Variable nicht definiert, fragt SQL*Plus interaktiv nach einem Wert. Bei einem Deployment ohne Terminal hängt das Skript dann oder läuft mit einem falschen Wert weiter. `SET DEFINE OFF` schaltet die Substitution ab.

Das Negativbeispiel ist `scripts/bad/bad_ampersand_no_define_off.sql`. Ein Gegenbeispiel mit `&` und `SET DEFINE OFF` gibt es unter `scripts/good/` nicht. Alle Dateien dort setzen `SET DEFINE OFF`, enthalten aber kein `&`.

## Warnungen

Die Regeln 9 bis 14 prüfen nur, ob die jeweilige Zeile irgendwo in der Datei vorkommt. Position und Reihenfolge spielen keine Rolle. Ein auskommentierter Befehl zählt nicht, weil der Checker `--`-Kommentare vorher entfernt. Alle Dateien unter `scripts/good/` enthalten den vollständigen Header und dienen damit als Gegenbeispiel für diese Regeln:

```sql
WHENEVER SQLERROR EXIT FAILURE ROLLBACK
SET DEFINE OFF
SET SQLBLANKLINES ON
SET SERVEROUTPUT ON
SPOOL /tmp/compliant_dml.log

-- ... Skript-Inhalt ...

SPOOL OFF
EXIT;
```

### 9. Fehlendes WHENEVER SQLERROR EXIT

Der Checker sucht eine Zeile, die mit `WHENEVER SQLERROR EXIT` beginnt. Was danach folgt (`FAILURE`, `ROLLBACK`, `SQL.SQLCODE`), prüft er nicht.

Ohne diese Einstellung setzt SQL*Plus ein Skript nach einem SQL-Fehler mit dem nächsten Befehl fort und beendet sich am Ende mit Exit-Code 0. Eine Deployment-Kette erfährt dann nicht, dass ein Schritt fehlgeschlagen ist. Mit `WHENEVER SQLERROR EXIT FAILURE` bricht SQL*Plus beim ersten Fehler ab und liefert einen Exit-Code ungleich 0.

Das Negativbeispiel ist `scripts/bad/bad_missing_whenever.sql`. Der Kommentar in dieser Datei spricht von `ERROR`, der Checker meldet den Fall aber als `WARNING`.

### 10. Fehlendes SET DEFINE OFF

Fehlt `SET DEFINE OFF` in der ganzen Datei, gibt der Checker eine Warnung aus, auch wenn die Datei kein `&` enthält. Kommt zusätzlich ein `&` vor, meldet Regel 8 die betroffenen Zeilen als Fehler. Den Hintergrund beschreibt Regel 8.

Das Negativbeispiel ist `scripts/bad/bad_missing_define_off.sql`, das nur ein `SELECT 1 FROM DUAL;` ohne `&` enthält.

### 11. Fehlendes SET SQLBLANKLINES ON

Fehlt `SET SQLBLANKLINES ON`, gibt der Checker eine Warnung aus, unabhängig davon, ob die Datei Leerzeilen in PL/SQL-Blöcken enthält. Der Meldungstext nennt den SQL*Plus-Standardwert `SQLBLANKLINES OFF` als Grund. Die konkreten Leerzeilen meldet Regel 6 als Fehler.

`scripts/bad/bad_empty_line_in_plsql.sql` löst beide Meldungen aus.

### 12. Fehlendes SET SERVEROUTPUT ON

Fehlt `SET SERVEROUTPUT ON`, gibt der Checker eine Warnung aus. SQL*Plus zeigt Ausgaben von `DBMS_OUTPUT.PUT_LINE` nur an, wenn `SERVEROUTPUT` eingeschaltet ist. Ohne die Einstellung fehlen diese Meldungen im Terminal und im Spool-Log.

Unter `scripts/bad/` gibt es dafür keine eigene Datei.

### 13. Fehlendes SPOOL

Fehlt eine Zeile, die mit `SPOOL` beginnt, gibt der Checker eine Warnung aus. `SPOOL <datei>` schreibt die Ausgabe von SQL*Plus in eine Datei. Ohne Spool gibt es laut README kein Log-File für den Betrieb. Der Checker prüft nicht, ob das Skript den Spool mit `SPOOL OFF` wieder schließt.

Unter `scripts/bad/` gibt es dafür keine eigene Datei.

### 14. Fehlendes EXIT

Der Checker sucht eine Zeile, die nur aus `EXIT` oder `EXIT;` besteht. `EXIT SQL.SQLCODE` oder `QUIT` zählen nicht. Die Position prüft er trotz des Meldungstexts „at end of script“ nicht.

Startet man SQL*Plus mit `sqlplus user/pw @skript.sql`, bleibt SQL*Plus nach dem letzten Befehl am Prompt stehen und wartet auf Eingaben, wenn das Skript kein `EXIT` enthält. Ein Deployment-Job kehrt dann nicht zur Shell zurück.

Unter `scripts/bad/` gibt es dafür keine eigene Datei. Der Test `test_exit_without_semicolon_accepted` zeigt, dass `EXIT` ohne Semikolon genügt.

### 15. DML ohne COMMIT oder ROLLBACK

Beginnt mindestens eine Zeile mit `INSERT`, `UPDATE`, `DELETE` oder `MERGE` und beginnt keine Zeile mit `COMMIT` oder `ROLLBACK`, gibt der Checker eine Warnung auf Dateiebene aus. Er prüft nur das Vorkommen in der Datei, nicht die Reihenfolge. Ein `COMMIT` innerhalb eines PL/SQL-Blocks zählt ebenfalls. Das `ROLLBACK` am Ende von `WHENEVER SQLERROR EXIT FAILURE ROLLBACK` zählt nicht, weil die Zeile nicht mit `ROLLBACK` beginnt.

SQL*Plus schließt eine offene Transaktion beim normalen `EXIT` standardmäßig mit einem Commit ab. Ob die Änderungen bestehen bleiben, hängt dann von dieser Einstellung (`EXITCOMMIT`) und vom Ende der Sitzung ab, nicht vom Skript. Ein explizites `COMMIT` oder `ROLLBACK` macht die Absicht im Skript sichtbar.

Negativbeispiele sind `scripts/bad/bad_no_commit.sql` (`INSERT`) und `bad_no_commit_merge.sql` (`MERGE`). Das korrekte Gegenbeispiel ist `scripts/good/compliant_dml.sql`.

### 16. Absoluter Pfad in einem @-Aufruf

Der Checker warnt bei Zeilen, die mit `@` oder `@@` beginnen und danach einen absoluten Pfad enthalten, also einen Unix-Pfad mit `/` oder einen Windows-Pfad wie `C:\` oder `C:/`.

`@datei.sql` startet ein weiteres Skript, `@@datei.sql` sucht es relativ zum Verzeichnis des aufrufenden Skripts. Ein absoluter Pfad funktioniert nur auf Rechnern mit genau dieser Verzeichnisstruktur. Die Meldung empfiehlt relative Pfade wie `@./sub.sql`.

Das Negativbeispiel ist `scripts/bad/bad_absolute_path.sql` mit je einem `@`- und einem `@@`-Aufruf. Unter `scripts/good/` gibt es kein Skript mit relativem Aufruf, die Tests `test_relative_at_call_no_warning` und `test_double_at_relative_call_no_warning` decken den Fall ab.

### 17. Nicht-ASCII-Zeichen in Kommentaren

Der Checker warnt bei Zeichen außerhalb von ASCII (zum Beispiel Umlauten) in diesen Kommentaren:

- Zeilen, die mit `--` beginnen,
- mehrzeilige Blockkommentare `/* ... */`, für jede betroffene Zeile,
- einzeilige Blockkommentare im SQL-Modus.

Ein `--`-Kommentar hinter Code in derselben Zeile prüft er nicht. Laut README und Meldungstext können Umlaute Probleme verursachen, wenn die `NLS_LANG`-Einstellung von Client und Server nicht zusammenpasst.

Unter `scripts/bad/` gibt es dafür keine Beispieldatei. Die Tests in der Klasse `TestNonAsciiInComments` erzeugen die Fälle selbst.

### 18. Reserviertes Keyword als Alias

Im SQL-Modus warnt der Checker, wenn nach `AS` unquotiert ein reserviertes Oracle-Wort folgt, zum Beispiel `AS DATE`, `AS TABLE` oder `AS LEVEL`. Die Liste steht in `_RESERVED` in `main.py`. Ein Alias in doppelten Anführungszeichen (`AS "DATE"`) löst keine Warnung aus. Innerhalb von PL/SQL-Blöcken findet diese Prüfung nicht statt.

Oracle erlaubt reservierte Wörter nur in doppelten Anführungszeichen als Bezeichner. Unquotiert lehnt die Datenbank das Statement mit einem Syntaxfehler ab.

Das Negativbeispiel ist `scripts/bad/bad_reserved_keyword_alias.sql` mit `SELECT sysdate AS DATE FROM DUAL;`. Unter `scripts/good/` gibt es kein Gegenbeispiel, der Test `test_quoted_keyword_alias_no_warning` deckt den gequoteten Fall ab.

## Grenzen der statischen Prüfung

Der Checker arbeitet zeilenbasiert mit regulären Ausdrücken. Daraus folgen einige Grenzen:

- Beim Entfernen von `--`-Kommentaren ignoriert er Zeichenketten. Ein `--` in einem Literal schneidet den Rest der Zeile für die Prüfung ab.
- Als Abschluss eines SQL-Statements akzeptiert er nur das Semikolon. Ein Statement, das mit `/` in einer eigenen Zeile endet, meldet er als Statement ohne `;`.
- Statements erkennt er nur am Zeilenanfang. Ein zweites Statement in derselben Zeile wie das erste prüft er nicht getrennt.
- Die Header-Regeln 9 bis 14 und die Unterdrückung von Regel 6 und 8 wirken für die ganze Datei, auch wenn die Einstellung erst nach der betroffenen Stelle steht.
- Ein offener PL/SQL-Block verdeckt alle folgenden Prüfungen für Semikolons und Aliase bis zum nächsten `/`.

Echte Syntaxfehler findet der Checker nicht. Die README beschreibt dafür eine zweite Stufe mit SQLcl gegen eine Datenbank.
