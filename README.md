# Sourced

An information source.

## Peer-to-peer storage

Open [`p2p.html`](./p2p.html) from the published site to try browser-based peer storage. Each browser stores article copies in IndexedDB and can replicate them directly to peers over WebRTC. Peers connect by exchanging peer IDs; PeerJS's public signaling service helps establish connections.

This is best-effort storage, not a permanent or globally discoverable network. A peer holding a copy must be online for retrieval, and browsers may clear local data. Keep backups of important information and connect only to peers you trust.
