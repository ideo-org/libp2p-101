# libp2p-101

PLDG learning & experimentation space for libp2p pubsub.

Reference codebase: `../go-libp2p-pubsub`

## Folder Map (progressive order)

| # | Folder       | What                              | Maps to source            |
|---|-------------|-----------------------------------|---------------------------|
| 1 | `hosts`     | Create libp2p hosts, connect peers | libp2p core               |
| 2 | `pubsub`    | Core pubsub system basics          | `pubsub.go`               |
| 3 | `flood`     | FloodSub - simplest protocol       | `floodsub.go`             |
| 4 | `gossip`    | GossipSub - the main protocol      | `gossipsub.go`            |
| 5 | `topics`    | Topics & subscriptions             | `topic.go, subscription.go` |
| 6 | `scoring`   | Peer scoring & gating              | `score.go, peer_gater.go` |
| 7 | `security`  | Signing, validation, blacklists    | `sign.go, validation.go`  |
| 8 | `disco`     | Peer discovery                     | `discovery.go`            |
| 9 | `trace`     | Message tracing & debugging        | `trace.go, tracer.go`     |
| 10| `demos`     | Full working examples              | end-to-end stuff          |

## How to use

- Start at `hosts/`, work your way down
- Each folder = one concept to explore
- Write small Go programs, break things, take notes
- Cross-reference with `../go-libp2p-pubsub` source
