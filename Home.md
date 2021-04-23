# Quickstart


1. Den Bot über Link hinzufügen: https://discord.com/oauth2/authorize?client_id=789857112360091658&permissions=125952&scope=bot

2. Setzen der nötigen Rollen.
   Um Einstellungen am Bot vornehmen zu können, benötigst Du eine Rolle mit dem Namen `NAK_REMINDER`.
   Im Idealfall haben die Betroffenen Personen eine Rolle, die den selben Namen wie die Zenturie hat, damit die Benachrichtungen höchste  Aufmerksamkeit erlangen können.
   Im folgenden Beispiel ist die Zenturie die A20b.

   ![Beispiel zum setzen eines Channels für Benachrichtungen](https://kreyoo.github.io/nak-vorlesungen-bot/images/roles.png)

3. Einstellen des Benachrichtungen-Channels

    Dazu die Nachricht `#set <Name der Zenturie>` in den gewünschten Channel senden.

    ![Beispiel zum setzen eines Channels für Benachrichtungen](https://kreyoo.github.io/nak-vorlesungen-bot/images/command_set.png)

    Danach sendet der Bot die Benachrichtungen in den Channel, in dem der Befehl erteilt wurde. Zu diesem Zeitpunkt ohne Daten zum Zoom-Meeting.

    ![Beispiel einer Benachrichtung ohne hinterlegten Zugangsdaten](https://kreyoo.github.io/nak-vorlesungen-bot/images/notification_nolink.png)

4. Die Zugangsdaten für Zoom-Meetings beim Bot hinterlegen.

    Dazu die Nachricht `#link <Modul-ID> <Link zum Meeting> <Kennwort zum Meeting>` in den gewünschten Channel senden.

    ![Beispiel zum hinterlegen der Zoom-Daten](https://kreyoo.github.io/nak-vorlesungen-bot/images/command_link.png)

    Danach werden die Zoom-Zugangsdaten des Moduls mit der Benachrichtung versendet.

    ![Beispiel einer Benachrichtung mit hinterlegten Zugangsdaten](https://kreyoo.github.io/nak-vorlesungen-bot/images/notification.png)



5. Weitere Befehle findest du mit dem Befehl `#help`








