                   +-------------------+
     +------------>+ Node Affinity     |   --> Matches labels on nodes (e.g., env=prod)
     |             +-------------------+
     |
     |             +-------------------+
     +------------>+ Pod Affinity      |   --> Place near similar pods (e.g., same app)
     |
     |             +-------------------+
     +------------>+ Pod Anti-Affinity |   --> Avoid same node/pod combination
