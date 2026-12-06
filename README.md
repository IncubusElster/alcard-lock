# Alcard session locker

[English security guide](https://github.com/IncubusElster/alcard/blob/main/docs/en/security.md) · [Безопасность и блокировка на русском](https://github.com/IncubusElster/alcard/blob/main/docs/ru/security.md)

`alcard-lock` is the independent `ext-session-lock` Wayland client. It uses the current user's real PAM conversation; Shell presence, a recovery journal or a successful renderer test is not an unlock authority. The installed Graphics supervisor keeps the locker independent of Shell restarts and handles recovery/service-loss policy.

`alcard-lock` — самостоятельный клиент Wayland `ext-session-lock`. Он использует настоящую PAM conversation текущего пользователя; присутствие Shell, журнал восстановления или успешная проверка отрисовки не дают права разблокировать сессию. Supervisor установленной Graphics-сессии отделяет locker от перезапусков Shell и реализует политику восстановления/потери служб.

- [Authentication and recovery contract (EN)](https://github.com/IncubusElster/alcard/blob/main/docs/en/security.md) / [Контракт авторизации и восстановления (RU)](https://github.com/IncubusElster/alcard/blob/main/docs/ru/security.md).
- [Idle, explicit lock and suspend ordering (EN)](https://github.com/IncubusElster/alcard/blob/main/docs/en/power-audio.md) / [Простой, блокировка и порядок сна (RU)](https://github.com/IncubusElster/alcard/blob/main/docs/ru/power-audio.md).
- [Native PAM, compositor and VM acceptance (EN)](https://github.com/IncubusElster/alcard/blob/main/docs/en/testing.md) / [Проверки PAM, композитора и VM (RU)](https://github.com/IncubusElster/alcard/blob/main/docs/ru/testing.md).

This graphical application has an independent Cargo workspace/lockfile. Integration fixtures are compiled only for tests and are not installed in release APKs. / У графического приложения собственные Cargo workspace/lockfile; integration fixtures собираются только для тестов и не устанавливаются в release APK.

## Build and package

Clone recursively to obtain the pinned Alcairn libraries. The build requires Rust, pkg-config, xkbcommon development files and Linux PAM development files.

```sh
cargo test --locked --all-targets
cargo build --locked --release --bin alcard-lock
```

In the prepared Alcard Alpine aarch64 builder, set `ALCARD_LOCK_SOURCE` to the absolute path of this checkout and run `bash scripts/build-shell-apk.sh build lock` from the Alcard repository. The APK installs `/usr/bin/alcard-lock` and the Alpine policy from `data/alcard-lock.alpine` at `/etc/pam.d/alcard-lock`. The Ubuntu policy under `data/` is used by the Ubuntu integration fixture.
