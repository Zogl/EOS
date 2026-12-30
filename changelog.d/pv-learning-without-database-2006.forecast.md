**Adaptive PV forecast without a database.** `PVForecastAdaptiveAkkudoktor` starts to learn from
zero after every restart of EOS if `database.provider` is not set or `NoDB`. EOS now logs a warning
about it, `GET /v1/config/readiness` gives a hint, and the setup assistant of EOSdash shows it in
the step **PV system**, together with the setting. Set `database.provider` to `SQLite` or `LMDB` to
keep what the forecast learns
([#2006](https://github.com/Akkudoktor-EOS/EOS/issues/2006)).
