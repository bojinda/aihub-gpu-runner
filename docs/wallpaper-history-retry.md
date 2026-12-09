# Bounded Wallpaper history-read retry

Release: 0.2.0+wallpaper.retry.20261208.1

## Incident

During December 6-8, 2026, a Wallpaper request retained
both GPU reservations following a backend transport or
response failure. Subsequent unrelated requests timed out
waiting for resources.

Manual recovery retrieved the completed remote artifact
and released both reservations without replaying inference.
The original transport failure's underlying cause remains
unconfirmed.

## Correction

Continue observing the same submitted on-demand Wallpaper
prompt after eligible transport failures, within its original
execution deadline. Delay subsequent observations by up to
one second.

No submission replay, deadline extension, new persistent
state, dependency, or recovery authority is introduced.

Persistent failures can still require operator recovery.

## Qualification

- 42 Wallpaper regression tests passed, including two new
  transient/persistent transport failure cases.
- 78 additional HTTP, recovery and ownership tests passed.
- All 36 packaged and installed modules verified.
- Only backends.py changed among production Python modules.
- Privileged helper compatibility verified.
- Coordinated production cutover completed December 8.
- Two subsequent scheduled Ollama requests and one Wallpaper
  request reported success.

Live transient-failure injection was not performed.

Wheel SHA-256:
2f546d355447fdddd069d6b3aa9bdd1c9298a508f39d1a3934ffb380b1ad21bc
