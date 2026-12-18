# GoStream

GoStream is a self-hosted short-video community built with Go. Browse a full-height video feed, follow creators, publish videos with resumable uploads, and chat in private or in groups. The web client includes search, comments and replies, likes, favorites, and live notifications.

**Stack** · Go 1.27.2 · Gin · GORM · MySQL · Redis · RabbitMQ · MinIO · FFmpeg · HTML/CSS/JavaScript

![GoStream home with an immersive video feed](docs/screenshots/feed.png)

[Quick start](#quick-start) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Benchmarks](#benchmarks) · [Documentation](#documentation)

## Quick start

From the repository root, run the Go service with Go 1.27.2. The local profile stores data in SQLite and media on disk.

```sh
go run ./cmd/gostream
```

Open [localhost:8080](http://localhost:8080), create an account, and upload an MP4 to try the feed. For the full stack with MySQL, Redis, RabbitMQ, MinIO, and FFmpeg, see the [Compose and operations guide](docs/OPERATIONS.md#deployment-and-configuration) and [object storage setup](docs/MEDIA_OPERATIONS.md).

## Screenshots

Captured from a local GoStream instance using demo accounts and an original sample clip.

| Publish a video | Direct messages |
| --- | --- |
| ![Video publishing form with a selected MP4, title, and description](docs/screenshots/publish.png) | ![Direct chat showing two messages exchanged by demo accounts](docs/screenshots/chat.png) |

## How it works

The Go API is a modular monolith that also serves the static web client. The local profile runs as a single process. The Compose stack can run two API instances against shared services.

| Area | Core design |
| --- | --- |
| **Feed** | Following combines fan-out on write for regular creators with reads on demand for high-follower accounts. Durable jobs fill inboxes, cursors support pagination, and Redis caches selected feed pages. The recommendation feed scores freshness, engagement, and the viewer’s interests. [Feed design](docs/FEED_HYBRID.md) |
| **Video processing** | Uploads resume in 4 MiB chunks. Leased FFmpeg jobs transcode video and generate covers. The author can see failures and retry processing or upload a replacement. Media lives on disk or in MinIO. [Media operations](docs/MEDIA_OPERATIONS.md) |
| **Interactions and notifications** | SQL transactions keep interaction records, counters, and outbox events consistent. RabbitMQ uses publisher confirms, consumer deduplication, bounded retries, and dead letters. [Event delivery](docs/RABBITMQ.md) |
| **Instant messaging** | WebSockets deliver direct and group messages across API instances via Redis. SQL history supports reconnect and offline catch-up. Client message IDs prevent duplicate writes, and read acknowledgments are tracked per device. [Messaging guarantees](docs/IM.md) |
| **Engineering verification** | GitHub Actions runs Go tests, race checks, builds, and component integration tests. Browser automation covers publishing, interactions, and messaging. Health, readiness, and metrics endpoints support operations. [Test standards](docs/TEST_STANDARD.md) |

## Benchmarks

These measurements come from the workloads and environments shown below. The performance guide contains the setup, commands, and optimization history. [Performance guide](docs/PERFORMANCE.md)

| Benchmark | Workload | Result |
| --- | --- | --- |
| [Feed browsing](docs/benchmarks/feed-warm-cache-continuous-2026-11-10.json) | Single-host Compose, 2,002 users, 20,001 published videos, 4 scenarios at 10 and 20 concurrent clients | **856,152 requests across 24 benchmark rounds**, zero failures. Across rounds, the highest P95 was **103.15 ms** and the highest P99 was **131.54 ms**. |
| [Mixed Feed reads and writes](docs/benchmarks/feed-a04-mixed-2026-11-11.json) | MySQL 8.4 with Redis disabled, 20 concurrent clients, 3 rounds per strategy | **196,612 requests** and 120 publishes, zero failures. Median Following P95 fell from **34.016 ms** with SQL-only reads to **22.325 ms** with hybrid fan-out, a **34.37%** reduction. |
| [Group message delivery](docs/benchmarks/group-im-load-continuous-2026-11-09.json) | Two API instances, MySQL and Redis, 20 clients and 1,000 group messages | **19,000 recipient deliveries**. Sender ACK P95 **162.63 ms**, recipient delivery P95 **167.57 ms**. |

## Documentation

| Topic | Where to start |
| --- | --- |
| Architecture and data model | [Architecture](docs/ARCHITECTURE.md) · [Database](docs/DATABASE.md) |
| API integration | [API reference](docs/API.md) · [OpenAPI spec](docs/openapi.yaml) |
| Configuration, deployment, and recovery | [Operations](docs/OPERATIONS.md) · [Media storage](docs/MEDIA_OPERATIONS.md) |
| Test and release evidence | [Test standards](docs/TEST_STANDARD.md) · [Delivery status](docs/DELIVERY_STATUS.md) · [Acceptance report](docs/RELEASE_ACCEPTANCE.md) |
| Learn the codebase | [Learning guide](docs/LEARNING_GUIDE.md) · [Interview notes](docs/INTERVIEW_PREP.md) |

## License

GoStream is licensed under the MIT License; see [LICENSE](LICENSE).

The optional MinIO deployment builds the MinIO server from its pinned upstream source under AGPL-3.0. The Go MinIO client dependency is Apache-2.0. Their licenses and notices are separate from GoStream's MIT license; consult those components before redistributing a combined deployment image.

Image validation uses `golang.org/x/image` under BSD-3-Clause. Its [license notice](third_party_licenses/golang.org-x-image-LICENSE) is also copied into the API image.

RabbitMQ delivery uses the RabbitMQ-maintained Go client under BSD-2-Clause; its [license notice](third_party_licenses/rabbitmq-amqp091-go-LICENSE) is included in the API image.

OpenAPI test validation uses [kin-openapi](https://github.com/getkin/kin-openapi), under MIT; its [notice](third_party_licenses/kin-openapi-LICENSE) is retained. This validation dependency is used by tests.
