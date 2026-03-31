# Comment translation table — storm_awm

Original non-English (or legacy mojibake) text from `.cns`, `.cmd`, `.def`, and `.air` files is recorded here. In-source comments were updated to English where listed below.

## `aihelper2.cns` — variable block (Simplified Chinese → English)

| Original (concept) | English used in file |
|--------------------|----------------------|
| var1 对手判定出现后经过的时间 | Elapsed time since opponent's hitbox appeared |
| var2 取得对手stateno | Opponent stateno snapshot |
| var3 取得对手判定出现时间 | Time when opponent's hitbox appeared |
| var4 对手是否ai判断 | Opponent AI flag |
| var5-6 记录用 | Scratch / logging |
| var8 修正判定判断用 | Hitbox correction / validation |
| var9,var10 记录对手所用power | Opponent power usage tracking |
| var11 取得对手破防技性质 | Opponent guard-break move type |
| var12 空缺 | Unused |
| var13 本体挨打前动作记录，测试用 | Action before taking hit on root (debug) |
| var14 连段招式记录 | Combo move tracking |
| var15 本体判定出现时间记录，测试用 | Root hitbox appearance time (debug) |
| var16 对手身高记录（粗略） | Opponent height estimate (rough) |
| var17 连段时对手受身不能时间记录 | Opponent hitstun window during combos |
| var18 对手起身后投技无效时间 | Throw immunity after opponent stands |
| var19 对手helper增量记录 | Opponent helper delta tracking |
| var20-43 对手破防招式记录 | Opponent guard-break move records |
| fvar0-39 对手招式发生记录 | Opponent move startup tracking |

## `aihelper2.cns` — state labels (Japanese → English)

| Original | English used in file |
|----------|----------------------|
| 間違いで本体が来たら立ちへ移行 | Wrong helper; return root to stand |
| プレイヤー判定 | Player input detect |
| (inline) 「ヘルパー」のvar(59)に-1を入れる | Set helper var(59) to -1 when player mirrors input |
| 立ったら消失 | Destroy when standing / AI off |

## `hypers.cns` — state labels (Portuguese → English)

| Original | English used in file |
|----------|----------------------|
| 00 Tela Escura | Dark screen BG |
| Sombras | Afterimage shadows |
| P1 FOTO / P2 FOTO | P1 Photo layer / P2 Photo layer |
| P1 PORTRAIT / P2 PORTRAIT | P1 Portrait / P2 Portrait |

## `storm.air` — comments (Portuguese → English)

| Original | English used in file |
|----------|----------------------|
| CAIXA DE FOTO | Photo frame layer |
| FOTO | Photo layer |
