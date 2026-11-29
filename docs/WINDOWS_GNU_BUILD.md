# Windows GNU ツールチェーンでのビルド (MSVC / Windows SDK なし)

Visual Studio Build Tools や Windows SDK を入れずに、`x86_64-pc-windows-gnu` で
`device-hub.exe` をビルドする手順。通常の MSVC ビルド (CI と README の手順) は変わらない。

## 確認済みの範囲 (2026-11-29)

- `cargo build --release -p device-hub` が成功する (約 7 分半)。確認したのは `codex/logicool-lightspeed`
  ブランチで、mimalloc を外した後のもの
- 組み合わせ: Rust 1.95.0 `x86_64-pc-windows-gnu` (rustup を使わず配布 tarball から構成) +
  WinLibs GCC 16.2.0 UCRT (posix-seh, r3)
- 前提: `crates/device-hub/build.rs` が `CARGO_CFG_TARGET_ENV` が `gnu` のときスタック指定を
  `-Wl,--stack,16777216` に切り替えていること。手元のチェックアウトにこの分岐があるかを先に確かめる。
  無いと MSVC 形式の `/STACK:16777216` が GNU のリンカに渡り、リンクで失敗する見込み (未確認)

未確認: rustup での導入、`devhub-obs`、`cargo test` / `cargo clippy`、debug ビルド。

## 1. ツールチェーンを用意する

置き場所は例として `C:\toolchains` とする (変えるときは下の `T` を両方直す)。合計で数 GB になる。`%TEMP%` の配下は一時ファイルの掃除で
中身を消されることがあるので避ける。以下は Git Bash で実行した手順 (`tar.exe` は Windows 標準のもの、
7-Zip は別途インストール)。

```bash
T=/c/toolchains; mkdir -p $T/downloads && cd $T/downloads

# Rust 1.95.0 (2026-04-16 配布) の 4 コンポーネントと、WinLibs GCC
for c in rustc cargo rust-std rust-mingw; do
  f=$c-1.95.0-x86_64-pc-windows-gnu.tar.xz
  curl -sSfL -o $f https://static.rust-lang.org/dist/2026-04-16/$f
  curl -sSfL -o $f.sha256 https://static.rust-lang.org/dist/2026-04-16/$f.sha256
done
W=winlibs-x86_64-posix-seh-gcc-16.2.0-mingw-w64ucrt-14.0.0-r3.7z
R=https://github.com/brechtsanders/winlibs_mingw/releases/download/16.2.0posix-23.1.3-14.0.0-ucrt-r3
curl -sSfL -o $W $R/$W; curl -sSfL -o $W.sha256 $R/$W.sha256
sha256sum -c *.sha256            # すべて OK になることを確認する

# Rust: 各 tarball の components に書かれたフォルダを 1 か所に重ねる
mkdir -p $T/stage $T/rust-1.95.0-gnu && cd $T/stage
for c in rustc cargo rust-std rust-mingw; do /c/Windows/System32/tar.exe -xf ../downloads/$c-1.95.0-x86_64-pc-windows-gnu.tar.xz; done
for d in */; do for comp in $(cat $d/components); do cp -r $d/$comp/. $T/rust-1.95.0-gnu/; done; done
rm -f $T/rust-1.95.0-gnu/manifest-*
$T/rust-1.95.0-gnu/bin/rustc.exe -vV   # host: x86_64-pc-windows-gnu

# GCC (ring や hidapi など C を含むクレートのコンパイルに使う)
mkdir -p $T/winlibs-gcc-16.2.0-ucrt && cd $T/winlibs-gcc-16.2.0-ucrt
"/c/Program Files/7-Zip/7z.exe" x -y ../downloads/$W   # mingw64/ ができる
```

`stage/` と `downloads/` は終わったら消してよい。rustup を使わないので `rust-toolchain.toml` は
参照されない (バージョンは上の tarball で固定される)。

## 2. fxc の代わりを用意する

release ビルドでは `vendor/gpui-pre-windows/build.rs` が HLSL シェーダーを fxc でコンパイルする
(debug ビルドではこの処理を飛ばす)。fxc は次の順に探され、見つからなければビルドが止まる。

1. 環境変数 `GPUI_FXC_PATH` のパス
2. PATH 上の `fxc.exe`
3. インストール済み Windows SDK の `bin\<最新版>\x64\fxc.exe`

Windows SDK の fxc.exe があればそれで足りるはず (この組み合わせは未確認)。ただし SDK があると
rc.exe も見つかり、下の「注意」のとおり `.res` が GNU のリンカに渡るので、そちらが通るかも確かめる。

SDK を入れない場合は、fxc と同じ呼び出しに応える代替ツールを `GPUI_FXC_PATH` で渡す。2026-11-29 の
確認では、System32 の `d3dcompiler_47.dll` の `D3DCompileFromFile` を呼ぶ自作の代替ツールを使ったが、
**そのソースは残っていない**。作り直すときに満たす条件は次のとおり。

- 呼ばれ方: `<tool> /T <vs_4_1|ps_4_1> /E <エントリ名> /Fh <出力.h> /Vn <変数名> /O3 <shaders.hlsl>`
  (`shaders.hlsl` は同じフォルダの `alpha_correction.hlsl` と `liquid_glass.hlsl` を `#include` するので、
  相対 include を解決できること。`D3DCompileFromFile` なら `D3D_COMPILE_STANDARD_FILE_INCLUDE` を渡す)
- 出力: `/Fh` のファイルに `const BYTE <変数名>[] = {68,88,66,67,...};` の形でバイト列を書く
  (10 進でよく、末尾のカンマも可。DXBC なので先頭は 68,88,66,67)。
  build.rs は最初の `const BYTE` の後の `=` から末尾までを取り、`{}` を `[]` に置き換えて Rust の
  定数にするので、宣言の後ろに余計な文字を置かない
- 失敗したら 0 以外で終了し、理由を stderr に出す

## 3. ビルドする (PowerShell)

```powershell
$T = 'C:\toolchains'
$env:CARGO_HOME = "$T\cargo-home"           # 既存の ~/.cargo と分ける (任意)
$env:GPUI_FXC_PATH = '<fxc か代替ツールのパス>'
$env:PATH = "$T\rust-1.95.0-gnu\bin;$T\winlibs-gcc-16.2.0-ucrt\mingw64\bin;$env:PATH"
Set-Location '<device-hub のリポジトリ>'
cargo build --release -p device-hub         # 成果物: target\release\device-hub.exe
```

PATH は Rust と WinLibs を先頭に置く。ほかの MinGW や rustup の cargo が先に見つかると、
別のリンカやツールチェーンが使われうる。

## 注意

- **アイコンとバージョン情報**: `build-support/icon.rs` は rc.exe (Windows SDK) で埋め込む。
  見つからなければ `rc.exe (Windows SDK) が見つかりません` と警告して、アイコンなしの exe を作る
  (ビルドは成功する。確認済みのビルドはこの状態)。rc.exe が見つかると、できた `.res` をターゲットを
  問わずリンカに渡す (`link.exe` 向けの作り)。GNU のリンカがこれを受け付けるかは未確認で、
  リンクに失敗するおそれがある
- **mimalloc を使わない**: mimalloc v3 を windows-gnu で静的リンクすると、スレッド終了時の後始末が
  MSVC 専用の pragma でしか登録されず、終了したスレッドのヒープが解放されない。2 秒ごとの
  デバイススキャンのスレッド分が約 28 MB/分ずつ漏れ、2〜3 日でコミットが約 110 GB に達した
  (main では PR #2 で外した)。グローバルアロケータを差し替えるときは GNU ビルドで常駐させて
  Private Bytes が増え続けないかを確かめる
