---
title: PhyLock サポート / Support
---

# PhyLock サポート

PhyLock（ファイロック）は、スクリーンタイムを使って指定したアプリを制限し、解除のたびに身体・頭のクエストを課すiOSアプリです。すべての処理は端末内で完結し、データが外部へ送信されることはありません。

## よくある質問

**Q. PhyLockとはどんなアプリですか？**
A. ブロックしたアプリを開こうとすると、毎回ランダムな「クエスト」（端末を水平に保つ、逆順タイピング、シェイク、暗算など）の達成を求めることで、無意識のアプリ起動に摩擦をつくるアプリです。

**Q. スクリーンタイムの許可はなぜ必要ですか？**
A. 指定したアプリの起動を検知して遮断（シールド表示）するために、Appleの「スクリーンタイム（Family Controls）」権限が必要です。これは本アプリの中核機能です。

**Q. ロックの解除方法は？**
A. ブロック対象のアプリを開くとシールドが表示されます。「ロック解除」をタップするとクエストが始まり、達成すると設定した時間だけ一時的に使用できます。時間が過ぎると自動で再ロックされます。

**Q. クエストが難しすぎます。**
A. クエストの摩擦こそが本アプリの目的ですが、深夜帯（22:00〜翌6:00）は難易度が2倍に、短時間に何度も解除するとさらに難易度が上がる仕様です。時間帯や解除の頻度を変えると難易度が戻ります。

**Q. マイクが使えません。**
A. 設定アプリ → PhyLock で「マイク」へのアクセスが許可されているかご確認ください。マイクは「大きな声を出す」クエストの音量判定にのみ使用し、録音・送信は行いません。

**Q. ブロック対象のアプリを削除できません。**
A. 厳格モードが有効な間は、対象アプリの削除（解除）を防ぐため追加のみ可能です。厳格モードをオフにすると削除できます。

**Q. データは外部に送信されますか？**
A. いいえ。本アプリは通信機能を持たず、統計・設定などのデータは端末内にのみ保存されます。詳細はプライバシーポリシーをご覧ください。

**Q. アプリ内課金はありますか？**
A. 現行バージョンでは、アプリ内課金はありません。

## お問い合わせ

ご質問・不具合のご報告は GitHub Issues へお願いします。

- https://github.com/ra-mentukemen/ra-mentukemen.github.io/issues

---

# PhyLock Support

PhyLock is an iOS app that uses Screen Time to restrict the apps you choose and asks you to complete a physical or mental quest every time you want to unlock them. Everything is processed on your device, and your data is never sent anywhere.

## FAQ

**Q. What is PhyLock?**
A. When you try to open a blocked app, PhyLock asks you to complete a random "quest" (hold the phone level, type a code backwards, shake the device, do mental math, and more), adding friction to mindless app-opening.

**Q. Why does it need Screen Time permission?**
A. The app uses Apple's Screen Time (Family Controls) to detect when you launch a selected app and to show a shield. This is the core function of the app.

**Q. How do I unlock?**
A. Open a blocked app and a shield appears. Tap "Unlock" to start a quest; completing it grants temporary use for the time you set, and the app re-locks automatically afterward.

**Q. The quests are too hard.**
A. The friction is the point of the app. Difficulty doubles during night hours (10 PM–6 AM) and increases if you try to unlock repeatedly in a short time. It returns to normal based on the time and your unlock frequency.

**Q. The microphone isn't working.**
A. Check Settings → PhyLock and make sure Microphone access is allowed. The microphone is used only to measure volume for the "shout" quest; audio is never recorded or transmitted.

**Q. I can't remove a blocked app.**
A. While Strict Mode is on, blocked apps can only be added (not removed) to prevent bypassing. Turn Strict Mode off to remove them.

**Q. Is my data sent anywhere?**
A. No. The app has no networking, and stats and settings stay on your device. See the Privacy Policy for details.

**Q. Are there in-app purchases?**
A. The current version offers no in-app purchases.

## Contact

For questions or bug reports, please open an issue:

- GitHub Issues: https://github.com/ra-mentukemen/ra-mentukemen.github.io/issues
