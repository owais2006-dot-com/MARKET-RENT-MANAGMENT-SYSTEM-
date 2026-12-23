# Dependency Security

`npm audit --omit=dev` reports **0** vulnerabilities in frontend and **7** advisories (5 moderate, 2 high) in backend `exceljs@4.4.0` transitive dependencies (`unzipper`, `archiver`, `glob`, `uuid`), mitigated at runtime by `assertSafeXlsxBuffer`.
