# Kanalkampf 1940 (FightandFlight)

Warbird-Luftkampf über der Straße von Dover, August 1940 – Spitfire, Hurricane, Bf 109, Bf 110 gegen He 111, Do 17, Ju 88 und Ju 87. Läuft im Browser, fürs Handy im Querformat gebaut.

**Spielen:** https://harryer46.github.io/FightandFlight/

## Einsätze
- Bomberabfang Dover, Stukas am Konvoi, Begleitschutz, 1 gegen 1 (KI), Freiflug
- **PvP online:** Duell bis 3 Siege oder „Bomber verteidigen“ (einer schützt 12 Bomber als Luftwaffe, der andere greift sie als RAF an)

## Multiplayer
WebRTC über Trystero (Signalisierung über Nostr-Relays), TURN-Fallback über den Cloudflare-Worker `pp-turn` (wie Pocket Peasants) und Metered.
Beide Spieler tragen denselben **Raumcode** ein; er ist zugleich das Passwort. Der Gastgeber simuliert Bomber, Bordschützen und Flak.
Datenverbrauch: grob 20–40 MB pro Stunde Spiel, über TURN nur, wenn keine direkte Verbindung zustande kommt.

Der Cloudflare-Worker erlaubt standardmäßig nur `https://harryer46.github.io` – passt für dieses Repo.
