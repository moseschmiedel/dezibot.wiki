# Allgemein
- Es gibt Master und Slaves.
- Alle sind Dezibots.
- Master hat Zusatzhardware (Ladestation).
- Master hat dauerhafte Stromversorgung (USB).
- Master sendet IR-Positionssignal auf ??Hz.
- Slave kann in Richtung IR-Signal laufen um Ladestation zu finden.
- Ladestation ist mechanisch so konzipiert, dass ein Verpolungsschutz sichergestellt ist.

# Kommunikation
## Master verwaltet Queue
- Slaves müssen sich beim Master mit ihrem Akkustand anmelden.
- Master wählt einen der angemeldeten aus.
- Gewählter Slave geht zur Ladestation, andere Slaves müssen den Platz unmittelbar vor der Ladestation freihalten.
- Weglänge wird aktuell ignoriert.