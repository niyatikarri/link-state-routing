# Link-State Routing Control Plane

The control plane for a link-state router, written in Java. It takes a shortest-path tree for the
network, derives a **next-hop forwarding table** from it, and publishes each table as an **atomic
generation** so the data plane never reads a half-built table while it is being recomputed live.

> Full engineering write-up (architecture, the atomic-publish invariant, verification):
> **https://niyatikarri.github.io/p3-link-state-routing.html**

## What I implemented vs. what was provided

This was Project 3 in CSC 138 (Computer Networks) at Sacramento State. The engine ships as a
starter file, `cpe.java`, with two methods left to complete — those two methods are my work:

- **`ForwardingTableBuilder.build`** — turns the solver's shortest-path tree (distances +
  predecessor map) into a next-hop forwarding table: walk each destination's predecessor chain
  back to the source to find the first hop, emit an explicit *unreachable* entry for any
  destination with no path, and return the table unmodifiable.
- **`RoutingController.handle`** — the control-plane lifecycle on one ordered, `synchronized`
  path: accept exactly one initialization (reject a link change before init, or a second init,
  with `IllegalStateException`), recompute every source's table from a single graph snapshot, and
  publish it as one new generation, advancing the generation counter exactly once per accepted
  event.

**Provided as course scaffold** (included here so the project builds and runs, with the
instructor's permission to publish course materials): everything else in `cpe.java` — the TCP
server and virtual-thread connection handling, the `DijkstraSolver` that computes the shortest-path
tree, the graph and record types, the forwarding store, and the JSON wire layer — plus the two test
drivers, `ForwardingTests.java` and `TopologySimulator.py`.

## Build & run

Requires a JDK (built and tested on JDK 21) and, for the integration test, Python 3.

```sh
# Unit tests for the forwarding-table builder
javac --release 21 cpe.java ForwardingTests.java
java ForwardingTests

# Run the control-plane engine (listens on 127.0.0.1:8080)
java --source 21 cpe.java

# In a second terminal, with the engine running: integration test
python3 TopologySimulator.py --port 8080
```

A passing unit run ends with `9/9 cases passed`. The integration test prints a `PASS` line for
each topology transition and finishes with a single combined `PASS` summary line; it stops at the
first failed transition.

## Design notes

- **Next hop, not full path.** The solver yields a predecessor tree; the forwarding table needs
  only the first hop toward each destination, so the table stays one entry per destination.
- **Atomic generation publishing.** Each accepted event builds every source's table from one graph
  snapshot, then publishes it as a single complete generation. A reader sees the whole old
  generation or the whole new one — never a partial table. Generations are monotonically numbered
  and carry ordered `nanoTime` acceptance/compute/publish stamps.
- **Rejections change nothing.** An out-of-lifecycle or invalid event is refused and the installed
  generation stays exactly as it was, so a bad request can't corrupt good routing state.

## Verification

- **9/9** focused unit tests on `ForwardingTableBuilder.build`: self-routes, direct neighbours,
  multi-hop paths, unreachable destinations, equal-cost tie-breaking, billion-scale path costs, an
  unmodifiable-table check, and a rebuild that drops routes that no longer exist.
- **Integration test** against an independent Floyd-Warshall oracle (a second, differently-written
  shortest-path implementation): a 5-router network is driven through initialization, link
  failures, a partition, and recovery, and after every step the engine's published tables and
  per-query answers are compared to the oracle for every source–destination pair. Invalid requests
  are checked to leave the installed generation unchanged.

## License / attribution

Course project published with the instructor's blanket permission to publish coursework. Starter
scaffold (TCP server, `DijkstraSolver`, data types, store, JSON layer, and both test drivers)
provided by the course; the `ForwardingTableBuilder.build` and `RoutingController.handle` methods
in `cpe.java` are my own work. AI assistance (Anthropic's Claude) was used to explain the
derivation and help write and test those two methods, as noted in the `cpe.java` header; reviewed
and tested by me.
