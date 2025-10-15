🗂 **NKTgLaw Library Structure**

| Folder / File            | Description                                                                 |
|---------------------------|-----------------------------------------------------------------------------|
| .github/workflows/        | CI/CD pipelines for automated builds and multi-language testing (e.g., qsharp-test.yml) |
| api/                      | REST and gRPC API implementations exposing NKTg computations               |
| benchmarks/               | Performance and precision benchmark files (e.g., benchmark.qs)            |
| clients/                  | Wrappers and SDKs for over 150 programming languages                       |
| core/                     | Core library implemented in C++ / Rust / Go (nktg.hpp)                     |
| docs/                     | Technical documentation, design notes, and roadmap                         |
| examples/                 | Minimal standalone examples implementing NKTg calculations                 |
| foundations/              | Theoretical basis, NKTm unit, experimental verification                     |
| sdk/                      | Python SDK (__init__.py) for integration                                   |
| server/                   | API server logic (e.g., app.py) for REST and gRPC endpoints                |
| tests/                    | Unit, integration, and edge case tests (test_edge.cpp)                     |
| tools/                    | Utility scripts such as linters or formatters (lint.sh)                     |
| .gitignore                | Git exclusion configuration                                                |
| CHANGELOG.md              | Version history                                                            |
| CITATION.cff              | Formal citation metadata                                                   |
| CMakeLists.txt            | CMake build configuration                                                  |
| CODE_OF_CONDUCT.md        | Community guidelines                                                       |
| CONTRIBUTING.md           | Contribution workflow                                                      |
| FUNDING.yml               | Funding and sponsorship configuration                                      |
| LICENSE                   | GPL-3.0 Open-source license                                                |
| LICENSE-commercial.txt    | Commercial license terms                                                   |
| README.md                 | Project overview and instructions                                          |
| SECURITY.md               | Security policy and vulnerability reporting                                 |

