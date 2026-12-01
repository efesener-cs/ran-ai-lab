# Dependency provenance

External trees are not included in this repository. These are the locally
inspected revisions; a commit identifier does not capture local changes,
compiler flags, generated headers or prebuilt library contents.

The main branch expects dependencies built on the host. Optional image/launcher
recipes are preserved on `feat/docker-support`; they are not installed or invoked
by main. The revisions below describe previously inspected source trees, not
proof that every new scenario builds or runs against them.

| Component | Source | Inspected revision | Local use |
|---|---|---|---|
| ns-O-RAN ns-3 mmWave | https://github.com/wineslab/ns-o-ran-ns3-mmwave | `208e553148755161dc4466b30654d75c6e58832b` in local fork https://github.com/efesener-cs/ns-o-ran-ns3-mmwave | Native ns-3.38 dependency build |
| mmwave-LENA-oran | https://github.com/MinaYonan123/mmwave-LENA-oran | `3b4c4f10d46129ba2e8ca382374459ba27051fdb` | Live ns-3.42, KPM v3 integration |
| FlexRIC | https://gitlab.eurecom.fr/mosaic5g/flexric.git | `46af1074d3580eed515fb84a88099c099e15b6e4` | Near-RT RIC and monitoring xApp |

The native builder expects a built sibling `ns-o-ran-ns3-mmwave` tree.
The live runner discovers compatible trees on the host and accepts
explicit `--flexric` / `--ns3` paths. The required SDKs and built libraries must already be installed.
Matching E2AP v1 and KPM v3 plus locally installed e2sim headers/libraries are
required. Follow each upstream build's own dependency and license instructions;
the legacy entry points do not install or vendor those dependencies automatically.
Docker installation recipes, if needed, belong to the optional feature branch.

The live runner selects an available matching GCC/G++ pair and excludes GCC 11
for this FlexRIC tree. It builds FlexRIC in run-local directories and relinks
against existing ns-3 libraries; it does not rebuild the full radio stack.
Native and live backends use different ns-3 versions and must not be compared
as interchangeable performance environments.

The earlier bundled scenario and its Python generation/extension scripts have been removed. New runs require an explicitly supplied self-contained C++ source; its bytes are copied unchanged and hashed. Topology, traffic, application counters, trace output, and any RRC bridge are now the source author's responsibility. Historical results still refer to the earlier scenario. The native cache tracks source bytes, compiler/dependency paths and library size/mtime signatures; binary hashes are recorded separately. These cache signatures do not constitute a hermetic dependency snapshot.
KPM overrides: measurement matrix shape, owned names/IMSI and safe decoding.
The KPM-only SQLite wrapper omits unused NR RRC payload logging and fails
explicitly if that payload is requested. E2 RC actuation is not implemented.

NumPy is used for local model fitting/tests. Runtime inference uses Python's standard library. Main exports CSV and has no matplotlib/EDA or PostgreSQL layer. Trained weights,
measurements, execution reports, dependency binaries
are local artifacts excluded from publication. `tests/fixtures/model.json`
is synthetic test input, not a trained-model artifact.

## Build and evidence by mode

| Mode | Source and local build behavior | Protocol and evidence |
|---|---|---|
| Host native | The ns-O-RAN tree above supplies ns-3.38. The lab snapshots the supplied scenario unchanged and builds it against the selected SDK. See [native execution](RUNNING.md). | Simulator traces and CSV control. The ns-3 dependency alone does not establish an E2 session. |
| Host live or prepared container | The mmwave-LENA-oran and FlexRIC trees above, plus the host e2sim installation, supply the live dependencies. The [KPM build wrapper](../labcore/portable_build.py) configures the run-local monitor and applies its KPM/SQLite compatibility adjustments. See [live execution](RUNNING.md). | E2AP v1 and KPM v3.00 monitor traffic. Model decisions use simulator trace windows and the optional CSV-to-RRC path. |
| Dependency images | The [Dockerfile](../Dockerfile) pins all source repositories, revisions and build commands. The `native` recipe builds wineslab o-ran-e2sim at `951b3e9e99b47260f1525d2a95fa4b2f8065530e`. The `live` recipe builds MinaYonan123 e2sim-kpmv3 at `732d64703bb7f4ba585c434a133cf4cf23972298` and uses GCC 12 and the KPM build wrapper. See [container setup](CONTAINERS.md). | The image records `/opt/dependency-revisions.txt` and `/opt/python-packages.txt`. Live monitoring uses the same E2AP and KPM settings as the host live wrapper. |
| 5G SA and synchronized 5G-LENA reference | `pilot-5g/sa/Dockerfile` pins Open5GS 2.8.0, UERANSIM 3.2.8 and a Prometheus dependency revision. `pilot-5g/nr/Dockerfile` pins the ns-3.46 and 5G-LENA 4.1.1 source archives by SHA-256. `pilot-5g/cross-layer/README.md` records the local scenario and build. | Local SA registration and benign RF, MAC/RRC, and IPv4 windows. |
| FlexRIC E2 monitoring pilot | `pilot-5g/e2/build.sh` archives FlexRIC revision `f56d4487507c7ace392f1ec3f598e7eeda670acc`. Its Dockerfile applies the local `kpm-report-style-4.patch`. | E2AP 3.01 and E2SM-KPM 3.00 over loopback. The [capture manifest](../deliverables/ran-ai-data-v4-curated/local-e2-isac-pilots/e2/parquet/MANIFEST.json) records the image and file digests. |
| ISAC availability pilot | `pilot-5g/sensing/README.md` records the local model, generator, build image, and commands. The [pilot manifest](../deliverables/ran-ai-data-v4-curated/local-e2-isac-pilots/sensing/pilot/MANIFEST.json) pins the generator and output by SHA-256. | Paired model windows for clear path and benign occlusion. |

The `pilot-5g/` paths are relative to
`$HOME/Projects/network/ran-parquet-training`. The
[local data card](../deliverables/ran-ai-data-v4-curated/README.md) links the
curated Parquet manifests. The paper and UDP baseline source bundle live under
`$HOME/Projects/network/ran-ai-paper`.
