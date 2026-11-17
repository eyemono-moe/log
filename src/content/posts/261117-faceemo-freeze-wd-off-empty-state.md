---
title: 【VRChat】WD OFFのレイヤーの空のステートでFaceEmoの表情が固まる
createdAt: 2026-11-17T14:52:59.098Z
category: tech
tags:
    - VRChat
---

自作ギミックを[Modular Avatar](https://modular-avatar.nadena.dev/ja/)(MA)のMerge AnimatorでFXに足したら、そのギミックを一度動かしたあと、[FaceEmo](https://suzuryg.booth.pm/items/4915091)の表情が変わらなくなった。
固まるのは操作した時点の表情で、ギミックを止めても戻らない。
原因はギミック側のレイヤーの作りで、FaceEmoとVRChatには問題がなかった。

## 原因

次の3つが重なると起きる。

- アバターのFXがWrite Defaults(WD)ONで動いている。FaceEmoの生成するアニメーターはWD OFFだが、FaceEmoはMerge Animatorの「Match Avatar Write Defaults」をONにして足しているので、ビルド後のFXではアバターに合わせてWD ONになっていた。
- そこへ、Merge Animatorの「Match Avatar Write Defaults」をOFFにして、WD OFFのレイヤーを足している。
- そのレイヤーに、モーションが空(None)のステートと、クリップを再生するステートがある。

このレイヤーが一度クリップを再生し、そのあとモーションの空のステートに入ると、以後FaceEmoが選んだ表情が顔に反映されなくなる。
FaceEmoは表情を選び続けていて、再生ステートも切り替わっているのに、顔のブレンドシェイプだけが動かない。

パラメータドライバーを載せるだけのステートはモーションを空にしがちで、そこにタイミング調整用の短いクリップを1つだけ足すと、この形になる。
今回のアバターでは、足したレイヤーはFXの中でFaceEmoのレイヤーより後ろに並んでいた。
挙動から推測すると、WD OFFのレイヤーがクリップ再生時点の値を空のステートで書き続け、手前にあるFaceEmoのWD ONレイヤーの顔を上書きしているように見える。
Unityの仕様として文書で確かめたわけではなく、アバター全体がWD OFFで揃っている場合に同じことが起きるかも試していない。
FX、Merge Animator、Write Defaultsがそれぞれ何をしているかは、対処のあとの節で説明する。

## 対処

WD OFFのレイヤーではすべてのステートにクリップを入れる。
クリップの中身は見た目に影響しないものにする。
ここでは、どこからも参照されない非表示のGameObjectを非表示のまま保つカーブを1本だけ入れたクリップを使い回した。

```csharp
// どこからも参照されない非表示オブジェクト
var dummy = new GameObject("Dummy");
dummy.transform.SetParent(gimmickRoot, false);
dummy.SetActive(false);

// 中身のないクリップの代わりに、無害なカーブを1本だけ持つクリップ
var idle = new AnimationClip { name = "Idle" };
AnimationUtility.SetEditorCurve(idle,
    EditorCurveBinding.FloatCurve("Dummy", typeof(GameObject), "m_IsActive"),
    AnimationCurve.Constant(0f, 1f / 60f, 0f));

foreach (var state in emptyStates) state.motion = idle;
```

この修正を入れてアップロードし直し、実機でもギミックを動かしたあとに表情が固まらないことを確かめた。

Match Avatar Write DefaultsをONにして、WD ONの前提でレイヤーを組み直す手もある。
ただ、ステートを抜けても値を直前のまま残したい(たとえばコンストレイントのウェイトを保ったままFreezeToWorldだけを切り替えたい)ギミックではWD OFFが要るので、その場合はクリップを入れるほうで対処する。

## FXレイヤー、Merge Animator、Write Defaults

原因の説明に出てきた3つの仕組みを、今回の問題に関わる範囲でまとめておく。

### FXレイヤー

VRChatのアバターは役割ごとに分かれた複数のAnimator Controllerで動いている。
これを[Playable Layer](https://creators.vrchat.com/avatars/playable-layers/)と呼び、Base、Additive、Gesture、Action、FXがある。
どのコントローラーを使うかは、Avatar DescriptorのPlayable Layersで指定する。
Playable LayerはBase、Additive、Gesture、Action、FXの順に適用される[^vrc-layers]。

このうちFXはTransformの位置、回転、スケール以外のアニメーションを受け持つ層である。
GameObjectやコンポーネントの有効と無効の切り替え、マテリアルやシェーダーのアニメーション、ブレンドシェイプなどを扱う。
表情も、多くのギミックも、このFXで動いている。

FXは1つのAnimator Controllerで、その中に複数のレイヤーが並んでいる。
ブレンドが[Override](https://docs.unity3d.com/2022.3/Documentation/Manual/AnimationLayers.html)のレイヤーは、それより前のレイヤーのアニメーションを置き換える[^unity-layers]。
そのため、同じプロパティを複数のレイヤーが書くと、後ろのレイヤーの値が残る(ウェイトが1のとき)。
表情のレイヤーとギミックのレイヤーは別々に見えても、同じFXの中で同じプロパティを書くことがある。

### MAのMerge Animator

[Merge Animator](https://modular-avatar.nadena.dev/ja/docs/reference/merge-animator)はギミックのPrefabに付けておくコンポーネントで、アップロード時のビルド(NDMF)でそのAnimator Controllerのレイヤーとパラメータをアバターのコントローラーへ足してくれる。
足し先はFXなどのPlayable Layerから選ぶ。
足し先にもともとあるレイヤーは、置き換えられずに残る[^ma-merge]。
アバターのFXを手で編集しなくてよいので、ギミックを付け外ししやすい。

足したレイヤーの並び順は「Layer Priority」で決まる。
優先度の低いものから順に並び、アバターがもともと持っているコントローラーのレイヤーは、優先度0のMerge Animatorより前に置かれる。
優先度が同じMerge Animatorどうしは、ヒエラルキーの順に並ぶ。
今回はFaceEmoもギミックも優先度0で、ヒエラルキーの順にFaceEmoのレイヤーが前、ギミックのレイヤーが後ろに並んでいた。

「Match Avatar Write Defaults」は足すレイヤーのWDをアバター側に合わせて書き換えるかどうかの設定である。
ONにすると、アバターのWDがONかOFFのどちらかに揃っていれば、足すレイヤーもそれに合わせる。
アバター側がもともと混在しているときは書き換えない。
OFFなら、コントローラーに設定したままのWDで足す。
FaceEmoはONで足していたのでアバターに合わせてWD ONになり、ギミックはOFFにしていたので、WD ONのFXの中にWD OFFのレイヤーがそのまま入った。

### Write Defaults

[Write Defaults](https://docs.unity3d.com/2022.3/Documentation/Manual/class-State.html)はステートごとの設定で、そのステートのモーションがアニメーションしていないプロパティに、既定値を書き込むかどうかを決める[^unity-state]。

- ON：既定値を書き込む
- OFF：書き込まない。そのため直前の値が残る

OFFにすると、ステートを抜けたあとも値を残しておける。
ギミックで「値を保ったまま次の状態に移る」作りにしたいときは、OFFにすることになる。

一方、1つのFXの中にONとOFFが混ざると挙動が読みにくくなるので、どちらかに揃えたほうがよいとよく言われる。
今回の問題もWD ONのFXにWD OFFのレイヤーを混ぜた中で起きた。

## 原因の確かめ方

同じ症状に出会ったときに使える手順を、効いた順に並べる。

### OSCでFaceEmoの値を見る

まず、FaceEmoが止まっているのか、顔が上書きされているのかを分ける。
VRChatはOSCを有効にすると、アバターパラメータの変化を `127.0.0.1:9001` へUDPで送ってくる。
これを標準ライブラリだけで受けて、変化した値だけを出力するスクリプトを使った。

```python
import socket, struct, time

def read_str(data, i):
    end = data.index(b"\0", i)
    return data[i:end].decode(), (end + 4) & ~3

def parse(data, out):
    if data.startswith(b"#bundle\0"):
        i = 16
        while i + 4 <= len(data):
            size = struct.unpack(">i", data[i:i + 4])[0]
            parse(data[i + 4:i + 4 + size], out)
            i += 4 + size
        return
    addr, i = read_str(data, 0)
    tags, i = read_str(data, i)
    args = []
    for t in tags[1:]:
        if t in "if":
            args.append(struct.unpack(">" + t, data[i:i + 4])[0]); i += 4
        elif t in "TF":
            args.append(t == "T")
    out.append((addr, args))

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("127.0.0.1", 9001))
last = {}
while True:
    msgs = []
    parse(sock.recvfrom(65535)[0], msgs)
    for addr, args in msgs:
        if last.get(addr) != args:
            last[addr] = args
            print(time.strftime("%H:%M:%S"), addr, args, flush=True)
```

FaceEmoはジェスチャーから選んだ表情の番号を同期Intの `SYNC_EM_EMOTE` に書いている。
この値がジェスチャーに合わせて変わり続けているのに顔が動かないなら、FaceEmoではなくほかのレイヤーによる顔の上書きを疑う。
画像を同期パラメータで流すギミック(UZ OSC Artwork Displayなど)が入っていると、その値が毎フレーム大量に流れてほかの値が埋もれるので、その値は名前で除外しておくとよい。

### ビルド後のFXでWDの混在を見る

アップロードされるFXはNDMFの各プラグイン(MA、FaceEmo、Avatar Optimizerなど)を通ったあとのものになる。
シーン上のアニメーターを眺めても実物はわからないので、アバターの複製をNDMFで処理して、できあがったFXを書き出す。

```csharp
var clone = Object.Instantiate(avatar.gameObject);
AvatarProcessor.ProcessAvatar(clone); // nadena.dev.ndmf
var fx = clone.GetComponent<VRCAvatarDescriptor>().baseAnimationLayers
    .First(l => l.type == VRCAvatarDescriptor.AnimLayerType.FX).animatorController as AnimatorController;
// 各レイヤーについて、WD ONのステート数と、モーションが空のステートを列挙する
```

WD ONのレイヤーが並ぶ中にWD OFFのレイヤーが混ざっていて、そこに空のステートがあれば、それが候補になる。

### ビルド後のFXを編集モードで動かす

候補のレイヤーが本当に原因かは、ビルド後のFXを実際に動かして確かめた。
複製アバターのAnimatorにビルド後のFXを差し込み、編集モードで `Animator.Update` を回す。
Unityをbatchmodeで起動して `-executeMethod` から呼べば、GUIを触らずに何度でも試せる。

```csharp
animator.runtimeAnimatorController = fx;
animator.Rebind();
animator.SetBool("IsLocal", true);

void Step(int n) { for (int i = 0; i < n; i++) animator.Update(1f / 60f); }

animator.SetInteger("SYNC_EM_EMOTE", 5); Step(40); // 顔のブレンドシェイプを読む
animator.SetInteger("SYNC_EM_EMOTE", 0); Step(40); // 元に戻るかを見る

animator.Play("ClipState", layerIndex, 0f);       // 候補のレイヤーのステートを強制する
Step(30);
// もう一度SYNC_EM_EMOTEを切り替えて、顔が追従するかを見る
```

この方法ではパラメータドライバーが動かないので、レイヤーの状態は `Animator.Play` で強制する。
試した結果は次のとおり。

| 強制したレイヤーとステート                                                     | その後、表情が追従するか         |
| ------------------------------------------------------------------------------ | -------------------------------- |
| 全ステートにクリップがあるWD OFFのレイヤー                                     | 追従する                         |
| 空のステートがあるWD OFFのレイヤーで、クリップのステートから空のステートへ戻す | 追従しない。以後ずっと追従しない |
| 同じレイヤーの全ステートにクリップを入れたあと                                 | 追従する                         |

Gesture Managerでは再現しないことがある。
今回は、クリップのステートへ進む条件が手のコンタクトだったため、Gesture Manager上でその経路を動かせず、再現しなかったと考えている。

## ほかに疑った原因

どれも原因ではなかった。

- FaceEmoの表情ロック：両手で頭を触ると表情を固定する機能だが、OSCで見た `CN_EMOTE_LOCK_ENABLE` は一度もONにならなかった。
- アニメーターのパラメータを書き換えるクリップ(AAP)：タイミング調整用のクリップがAAPだったので疑ったが、中身をダミーのGameObjectの `m_IsActive` に差し替えても再現した。クリップの中身は関係ない。
- 同期パラメータの使いすぎ：同期パラメータが256 bitの上限を超えるとアップロードできないので、実行中にあふれることはない。また、大量の同期で遅れるのは他人から見た表情で、本人の画面の表情は通信の影響を受けない。

## 未確認のこと

- 原因の仕組みは挙動からの推測で、Unityの仕様としては確かめていない。
- アバター全体がWD OFFの場合に同じことが起きるかは試していない。

## 参考

- FaceEmo(BOOTH、無料)：<https://suzuryg.booth.pm/items/4915091>
- FaceEmoのドキュメント：<https://suzuryg.github.io/face-emo/ja/>
- Modular Avatar「Merge Animator」：<https://modular-avatar.nadena.dev/ja/docs/reference/merge-animator>
- VRChat Creator Docs「Playable Layers」：<https://creators.vrchat.com/avatars/playable-layers/>
- Unity Manual「Animation Layers」：<https://docs.unity3d.com/2022.3/Documentation/Manual/AnimationLayers.html>
- Unity Manual「Animation States」：<https://docs.unity3d.com/2022.3/Documentation/Manual/class-State.html>

[^vrc-layers]: [VRChat Creator Docs「Playable Layers」](https://creators.vrchat.com/avatars/playable-layers/)による。FXについては、HumanoidのTransformやマッスル以外のアニメーションはすべてFXに入れるべきだと書かれている。
[^unity-layers]: [Unity Manual「Animation Layers」](https://docs.unity3d.com/2022.3/Documentation/Manual/AnimationLayers.html)による。Overrideは前のレイヤーのアニメーションを置き換え、Additiveは前のレイヤーのアニメーションに足し込む。
[^ma-merge]: [Modular Avatar「Merge Animator」](https://modular-avatar.nadena.dev/ja/docs/reference/merge-animator)による。Layer PriorityとMatch Avatar Write Defaultsの挙動も同じページに書かれている。
[^unity-state]: [Unity Manual「Animation States」](https://docs.unity3d.com/2022.3/Documentation/Manual/class-State.html)のWrite Defaultsの項による。ONとOFFでその後どうなるか(OFFだと直前の値が残ること)は、このページには書かれていない。
