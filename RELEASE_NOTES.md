# Mitteilungszentrale 1.2.5 – Final

Für IP-Symcon ab 9.0. Build 104. Der Funktionsumfang entspricht Version 1.2.0.

- Die Instanzkonfiguration zeigt den Autor. Bestehende Instanznamen bleiben erhalten.
- Durchsagen verwenden die Lautstärke der ausgewählten Durchsage-Instanz. Frühere Lautstärkevorgaben pro Melderegel werden beim Update entfernt.
- Durchsagen und Push-Nachrichten werden über eigene Timer verarbeitet. Push kann auch während einer laufenden Durchsage versendet werden.
- Seit 1.1.1 werden ältere Melderegeln und Farbwerte über Symcons `Migrate()` übernommen.

Bestehende Bibliotheken über die Symcon-Modulverwaltung aktualisieren und die vorhandene Instanz weiterverwenden. Gespeicherte Meldungen bleiben erhalten.

[Installationsanleitung](https://github.com/MCVnet/SYMCON_Mitteilungszentrale/blob/main/docs/INSTALLATION.md) · [Handbuch](https://github.com/MCVnet/SYMCON_Mitteilungszentrale/blob/main/docs/HANDBUCH.md)
