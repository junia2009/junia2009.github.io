# junia2009.github.io

ユーザーのサイト。中身は、ゲームの URL を大文字・小文字ちがいで開いた人を、本当の URL へ送るためのものだけ。
(GitHub Pages のパスは大文字・小文字を区別する。ドングリンピックのリポジトリは `3D_party_game` なので、
小文字の `/3d_party_game/` は開けなかった。トレーラーの映像にも小文字の URL が入っている)

| ファイル | 中身 |
| --- | --- |
| `3d_party_game/index.html` | `/3d_party_game/` → `/3D_party_game/` |
| `404.html` | 見つからないページ。`/3d_party_game/…` `/myapps/…` などを本当の名前へ送る |
| `.nojekyll` | Jekyll を通さない |

ゲーム本体は、それぞれのリポジトリ(`3D_party_game`・`hover-dodge`・`MyApps`)から公開している。
