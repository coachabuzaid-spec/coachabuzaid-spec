# Developer quickstart and use cases

Start with the published releases and documented inputs. Use synthetic records, keep original inputs unchanged and pin the exact version you test.

| Use case | Component | Demonstration |
| --- | --- | --- |
| Nutrition target consistency | [FuelKit releases](https://github.com/coachabuzaid-spec/abuzaid-fuelkit/releases) | 150 g protein, 200 g carbohydrate and 60 g fat total 1,940 kcal by 4/4/9 arithmetic, 60 kcal below a 2,000 kcal target. |
| Workout data integrity | [Offline Sync releases](https://github.com/coachabuzaid-spec/abuzaid-offline-sync/releases) | Merge pending records with identical acknowledgement history; reject incompatible histories. |
| Workout progress | [Training Metrics releases](https://github.com/coachabuzaid-spec/abuzaid-training-metrics/releases) | Separate completed, skipped and pending sets; report recorded RPE coverage. |
| Readable interfaces | [Chromatic Engine releases](https://github.com/coachabuzaid-spec/abuzaid-chromatic-engine/releases) | An identical opaque text/background color pair has a 1:1 ratio and needs a different foreground. |
| Editorial motion | [Motion Math releases](https://github.com/coachabuzaid-spec/hex4d415a-motion-math/releases) | Interpolate declared scalar keyframes and clamp outside their time range. |
| Production quality | [Media Delivery Guard releases](https://github.com/coachabuzaid-spec/hex4d415a-media-delivery-guard/releases) | Plan distinct names for different file digests without writing files. |

## Try a package

Use the GitHub release attachments and version-specific README. For JavaScript packages provided as tgz, download the intended attachment and verify the published SHA-256 when available. In an empty project, install the local archive with npm install --offline --ignore-scripts --no-audit --no-fund followed by its local filename. Use the API examples in that release. The Python modules have source releases; check the version and run their tests before importing. Preview APIs may change.

## Report a reproducible issue

Open an issue in the relevant public repository. Include the version, runtime, synthetic inputs, expected behavior and actual behavior. Never include customer records, private health data, credentials or confidential media.

These components are scoped development tools, not clinical certification or proof of production integration. Stable versions, betas and commercial previews have distinct maturity levels.