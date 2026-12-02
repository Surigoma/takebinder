# セキュリティ例外

[English](security-exceptions.md)

## SEC-2026-12-02-01 tar

- 理由: `tar` 7.5.22に、8.0.0未満を対象とするhigh脆弱性（GHSA-25mm-r35j-6hgm、GHSA-mhqm-9wj8-w7r4など16件）が公開され、`task audit` が失敗するため。修正版の8.0.0以降は、導入時点ですべて7日間の公開待機期間内にある。
- 対応: `resolutions` で8.0.4へ固定し、このパッケージだけを `npmPreapprovedPackages` へ追加する。8.0.4は2026-11-30に公開された。
- 影響: YarnがViteの任意依存 `fsevents`（macOSのみ）へ暗黙に追加する `node-gyp` 経由の依存。`enableScripts: false` のため `node-gyp` は実行されず、アプリの実行時bundleには含めない。
- 失効日: 2026-12-08。失効後は `.yarnrc.yml` の `tar` 事前承認を削除し、固定と監査を維持する。
- 承認者: プロジェクト所有者の確認待ち。

## 解消済み: SEC-2026-08-10-01 nanoid

- 理由: high脆弱性GHSA-2v37-7h3g-55p8を修正すると当初考えられた3.3.17が、導入時点で7日間の公開待機期間内にあったため。その後、Advisoryの対象が3.3.18未満へ拡大された。
- 解消方法: `resolutions` で3.3.18へ固定する。3.3.18は2026-08-07に公開され、2026-08-15時点で7日間の待機期間を経過しているため、`npmPreapprovedPackages`から`nanoid`を削除した。
- 影響: ViteからPostCSSを介した開発時依存。アプリの実行時bundleには含めない。
- 解消日: 2026-08-15。
- 承認者: プロジェクト所有者。
