# Mafia

Secret role dealer for the Mafia party game. One HTML file, no backend.

**Play:** https://developabror.github.io/Mafia/

- Controller creates a room, players on the same Wi-Fi see it and tap to join.
- **Generate roles** deals 2 Mafia, 1 Sheriff, 1 Doctor; everyone else is a Villager.
- Each player taps their card to reveal their role. Mafia see their partner.

Phones are introduced through the free public PeerJS service (the Wi-Fi needs internet);
after that, game messages go directly between the phones.

To change the role counts, edit `ROLE_SETUP` near the top of the script in `index.html`.
