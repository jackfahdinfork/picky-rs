# ZzClawTerm 的 Picky 补丁队列

`jackfahdinfork/picky-rs` 的 `master` 跟踪 `Devolutions/picky-rs`。产品分支 `zzclawterm` 基于 `ea90aac79c65989804212a919e958e9b30a95439`，首次建立时没有旧产品分支。

## 补丁取舍

NyaTerm v2.1.7 的原生插件参考 `nyakang/picky-rs`，范围为上述基线至 `ded0c69de866e0274c16504080c59deb5820331b`，共两条提交。

- 适配 `003e60bcc9c0a25db7e3c626ba79d951e3fd24ff`，按用途拆成两个提交。其一用 RSA 0.10 的 `from_components_with_wide_primes` 兼容旧 PKCS#1、PKCS#8 和 OpenSSH 密钥。保留组件与 ASN.1 导入时的宽度检查，拒绝宽于模数的素数，沿用库的密钥校验。其二用 `Zeroizing` 管理生成密钥时克隆的素数及检查宽度时创建的临时整数。
- 跳过 `ded0c69de866e0274c16504080c59deb5820331b`。它只记录原分支备份和同步历史，本仓用本文维护基线与验证记录。

## 验证

Linux x86_64，Rust 1.100.0：

```sh
cargo +stable build --locked -p picky --all-features
cargo +stable test --locked -p picky --lib --all-features
cargo +stable test --locked -p picky --lib --all-features key::tests::generate_rsa_key -- --ignored --exact
cargo +stable test --locked -p picky-asn1 -p picky-asn1-der -p picky-asn1-x509 --lib
cargo +stable clippy --locked -p picky --all-features --lib --tests --no-deps
cargo +stable fmt -p picky -- --check
```

两份旧密钥样本在基线上导入失败，修复后通过；覆盖 PKCS 往返、公钥一致性、OpenSSH 导入及超宽分量拒绝。全特性库测试 357 项通过、10 项忽略，另单独运行其中的 4096 位生成用例通过。三个 ASN.1 包合计 95 项通过。格式检查通过，Clippy 在未修改的文件中有 15 条警告。功能测试未直接观测内存擦除，清理依赖 `Zeroizing` 的析构语义。

在 `zzclawterm-plugins@f00ff6d7` 的临时 native 工作区中，用本地四个 Picky 包及 `IronRDP@cd8f0c4c` 联调，保留 `nyakang/sspi-rs@5529a05500f9`。Rust 1.99.1 下执行：

```sh
cargo +1.99.1 build --locked --offline -p nyaterm-rdp-helper
cargo +1.99.1 test --locked --offline -p nyaterm-rdp-helper
```

RDP 助手 1.2.6 构建通过，110 项单元测试和 12 项生命周期测试通过。尚未验证组织版 SSPI、Windows、macOS 或真实远程连接。

## 同步与发布

1. 获取上游和组织仓引用，核对旧基线和产品分支的远端完整 SHA。用唯一的 `backup/zzclawterm-日期-短SHA` 分支保存旧队列；已发布的队列也在远端保留备份，以便旧锁文件取得原提交。
2. 只快进 `master`，执行 `git rebase --onto <新基线> <旧基线> zzclawterm`。逐条重放，删除上游已覆盖且有回归验证的补丁。更新本文，运行 `git range-diff <旧基线>..<备份分支> <新基线>..zzclawterm`，确认没有合并提交并重跑上述验证。
3. 首次正常推送。重写已发布队列时使用 `git push --force-with-lease=refs/heads/zzclawterm:<变基前核实的远端完整SHA> origin zzclawterm:refs/heads/zzclawterm`；租约失败先复核远端变更。
4. 按 picky-rs → sspi-rs → zzclawterm-plugins 的顺序发布。确认新提交可从远端取得后，消费方将 `picky` 7.0.1、`picky-asn1` 0.10.3、`picky-asn1-der` 0.5.9 和 `picky-asn1-x509` 0.16.2 统一指向 `https://github.com/jackfahdinfork/picky-rs` 的同一完整 revision，更新各自的 Cargo.lock 并复查依赖树。
