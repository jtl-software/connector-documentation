Worker
=======

Allgemeine Hinweise

    Der Worker ist ein Programm, welches in regelmäßigen Abständen Wawi-Instanzen ausführt, die über die Kommandozeile besondere Parameter bekommen und deshalb nur die Abgleiche ausführen

    Das "Intervall" vom Worker bezeichnet die Wartezeit zwischen zwei Abgleichen - ist also streng genommen falsch benannt - es läuft nicht "alle 5 Minuten ein Abgleich", sondern "zwischen zwei Abgleichen wird 5 Minuten gewartet"

        Es gibt ein Minimalintervall, damit die DB / Server nicht lahmgelegt wird weil ständig der Worker läuft

    Der Worker 2.0 kann als Dienst laufen - der Worker 1.0 nur über Umwege

        Ein Dienst hat keinen Zugriff auf die Benutzerobefläche - wenn der Worker als Dienst läuft, kann man also nicht die Statusanzeige vom Worker selber nutzen, sondern nur die von der Wawi

    Die Abgleiche im Worker sind exakt die selben Abgleiche wie in der JTL-Wawi

        Es gibt (glaub ich) bei Amazon ein paar Einstellungen für den Abgleich, die nur für den Abgleich im Worker gelten, aber dennoch ist der Code der selbe

        Sprich: Gibt es Probleme in einem Abgleich beim Worker, tritt das selbe Problem auch beim manuellen Abgleich auf und kann vom jeweiligen Abgleich-Supportteam gelöst werden

Was passiert alles auf dem Worker

    Abgleiche

        Amazon

        eBay

        Zahlungsabgleich

        Shop

        Connector

        FFN

        BI

        SCX

        Repricer

        Währungskurse

        XML-Import

        POS-Server

            Läuft solange bis der Server beendet wird

            Startet bei einem Fehler automatisch neu

    Workflows

        Zeitverzögerte Workflows

        Workflows, die von den Abgleichen angestoßen werden (Auftrag angelegt, Auftrag bezahlt, usw.)

    Shipping / Track & Trace

    WMS Picklisten erstellen

    Ausgabe

        Ausgaben, die von Workflows ansteuert werden

        Bei VCS-Lite auch Erzeugung von PDF-Dateien für den Upload von Amazon-Rechnungen

        Auch E-Mails mit PDF-Anhang werden durch die Ausgabe erzeugt

    Nutzungsdaten

        Wird in der UI nicht angezeigt und kann somit auch nicht gesteuert werden

Problemsuche
Ziele

Die Ziele der Problemsuche sind

    Eingrenzung des Fehlers auf einen Abgleich / Workflow / Ausgabe - und dann ab damit in das jeweilige Fachteam

    Reproduzierbarkeit herstellen - wir können im Grunde nicht Fehler beheben, die wir "sehen"

    Das Problem liegt in 95 von 100 Fällen nicht im Worker, sondern im Abgleich / Workflow / Ausgabe

Der Weg dahin:

    Reproduzierbarkeit:

        Ist der Fehler nur im Worker oder auch im normalen Abgleich?

        Ist der Fehler nur auf dem Worker-PC oder auch auf anderen PCs?

        Tritt der Fehler immer auf oder nur ab und an? Wenn ja - was ist anders wenn der Fehler auftritt?

    Wawi und Worker unterscheiden sich in

        dem angemeldeten Benutzer

        im Rechner / Betriebbsystem / Windows-Benutzer (Zugriffsrechte)

        in der Zeitzone / Uhrzeit

        in der Häufigkeit der Abgleiche - ein Problem, was nur bei einem von hundert Abgleichen kommt, wird einmal am Tag beim Worker passieren, aber praktisch nie beim manuellen Abgleich

    Eingrenzung der Probleme:

        Workflows deaktivieren um zu schauen ob es an den Workflows liegt oder an den Abgleichen

        Auf einem Wawi-Rechner den Abgleich manuell durchführen (liegt es ggf. an dem Worker-Rechner oder ist es ein allgemeines Abgleich-Problem)

        Auf dem Worker-Rechner mit dem Worker-User den Abgleich manuell durchführen (Repro

        Prüfen ob alle Rechner vom Händler die Zeit über das Internet beziehen - Abweichungen in der Zeit können zu falschen Anzeigen im Wawi-Dashboard führen (Das Wawi-Dashboard prüft, ob alle X Minuten ein Worker läuft - wenn jetzt die Zeiten / Zeitzonen unterschiedlich sind, ist die Anzeige falsch)

        Schauen ob es mit einem anderen Windows-Benutzer (ggf. mit Admin-Rechten) klappt

            List&Label schreibt viele temporäre Dateien - man kann sich den Rechner so zerlegen, dass es dabei zu Zugriffsproblemen kommt - hier hilft ein komplett neuer Windows-Nutzer oder die Wawi mit Admin-Rechten (wovon ich  ausdrücklich abrate)

    Mitloggen der Probleme

        JtlDiag schneidet die Abgleiche mit - das bringt aber nur was, wenn man eine Chance hat, das Problem auch zu sehen - JtlDiag kann man nicht einen Tag mitlaufen lassen, dann schmiert das Programm weg

            Die Tabs der Abgleiche heißen alle "JTL-Worker-Client.exe", deswegen wird zu Beginn des Prozesses ausgegeben um welchen Abgleich es sich handelt.

        Wenn ein Abgleich im Worker Probleme macht, werden ggf. Errorlogs auf dem Desktop abgelegt oder in die Db geschrieben (dbo.tErrorlog) - schauen was allgemein in der Logtabellen steht (dbo.tlog usw.)

        Man kann für List&Label die Debug-Protokolle erzwingen (1.5: Globale Einstellungen, 1.6: Formularverwaltung) - dadurch wird die Ausgabe aber global langsam und der Pfad muss auf allen Rechnern existieren



Typische Probleme

    Ein Abgleich stürzt mit einem Fehler ab: Es liegen Errorlogs auf dem Desktop oder in tErrorlog

    Der Worker-Rechner wird durch eine Firewall blockiert

    Es kommt eine Dialogbox mit "JTLwawi.DLL kann nicht geöffnet werden" oder sowas - da steht ein Fehlercode drinne, sowas wie 0x80131904. Der Fehlercode kann man bei Google nachschauen

        0x80131904 - Sql-Verbindung kann nicht hergestellt werden (Probleme mit dem Passwort, dem SQL-Server oder der Internetverbindung)

    Die Datenbankverbindung wird nachts unterbrochen durch eine Zwangstrennung oder ein Backup vom Server oder sowas

    Der Zahlungsabgleich hat einen Haken, der den im Worker deaktiviert

        Der Haken wird automatisch gesetzt, wenn eine falsche Anmeldung erkannt wird um mehrfache falsche Anmeldungen zu verhindern, sonst wird ggf. der Bankzugang gesperrt

        Der Algorithmus kann nicht immer sauber zwischen "Problem mit der Internetverbindung" und "Problem mit der Anmeldung" unterscheiden und wir gehen da auf Nummer sicher, da ein gesperrtes Bankkonto für die Händler ein echtes Problem ist

    Die Ausgabe kann sich weghängen wenn irgendwas mit den Rechten im Temp-Verzeichnis nicht stimmt - dann läuft es mit Admin-Rechten aber nicht mehr mit dem normalen Nutzer. Hier hilft es, einen neuen Windows-Nutzer anzulegen und den Worker darauf laufen zu lassen