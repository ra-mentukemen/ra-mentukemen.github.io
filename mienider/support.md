---
title: Mienider サポート / Support
---

# Mienider サポート

Mieniderは、写真・ファイル・フォルダを端末内で暗号化して保管するアプリです。保管庫は端末認証で開きます。詳しくは[プライバシーポリシー](privacy.html)をご覧ください。

## よくある質問

**Q. 保管庫のデータはクラウドへ同期されますか？**

A. いいえ。本アプリは保管庫を端末内に保存し、データを外部へ送信しません。端末のバックアップ対象からも除外されます。

**Q. 保管庫を別の端末へ移すには？**

A. 旧端末で「すべてを暗号化して書き出し」を選び、.ipvaultバックアップを作成してください。新しい端末で「バックアップを復元」から読み込みます。復元には書き出し時に設定したパスフレーズが必要です。

**Q. バックアップのパスフレーズを忘れました。**

A. パスフレーズを復元・リセットする方法はありません。開発者もバックアップを復号できないため、保管庫を書き出した際のパスフレーズをご確認ください。

**Q. 「暗号化せずに書き出し」とは何ですか？**

A. 保管庫から元のファイルやフォルダを暗号化せずに取り出す操作です。書き出したファイルは誰でも開けるため、保存先にご注意ください。

**Q. Face IDやTouch IDが使えない場合は？**

A. 端末のパスコード（Macではログインパスワード）で認証できる場合があります。端末側で認証機能が有効かご確認ください。

**Q. アプリを削除・再インストールしてもデータは残りますか？**

A. 保管庫は端末のバックアップ対象外です。アプリを削除する前に、必ず暗号化バックアップを別の場所に保存してください。バックアップがない場合、データを復元できないことがあります。

## お問い合わせ

ご質問・不具合のご報告は GitHub Issues へお願いします。Issueは公開される場合があります。写真、保管庫のバックアップ、パスフレーズなどの個人情報・秘密情報は投稿しないでください。

- https://github.com/ra-mentukemen/ra-mentukemen.github.io/issues

---

# Mienider Support

Mienider stores photos, files, and folders in an encrypted vault on your device. Device authentication is required to unlock it. See the [Privacy Policy](privacy.html) for details.

## FAQ

**Q. Is my vault synced to the cloud?**

A. No. The App stores the vault on your device and does not send its contents externally. Vault data is also excluded from device backups.

**Q. How do I move my vault to another device?**

A. On the original device, choose "Export All Encrypted" to create an .ipvault backup. On the new device, choose "Restore Backup" and enter the passphrase you set when exporting.

**Q. I forgot my backup passphrase.**

A. The passphrase cannot be recovered or reset. The Developer cannot decrypt your backup either. Check the passphrase you used when exporting the vault.

**Q. What does "Export Without Encryption" do?**

A. It exports the original files and folders without encryption. Anyone who can access those exported files can open them, so choose the destination carefully.

**Q. What if Face ID or Touch ID is unavailable?**

A. You may be able to authenticate with your device passcode (or your Mac login password). Check that authentication is enabled on your device.

**Q. Will my data remain if I delete and reinstall the App?**

A. The vault is excluded from device backups. Before deleting the App, save an encrypted backup somewhere safe. Without a backup, your data may not be recoverable.

## Contact

For questions or bug reports, please open a GitHub issue. Issues may be public; do not post photos, vault backups, passphrases, or other personal or confidential information.

- https://github.com/ra-mentukemen/ra-mentukemen.github.io/issues
