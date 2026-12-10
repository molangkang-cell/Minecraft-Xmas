# Minecraft-Xmas

마인크래프트 자바 **26.3** 용 크리스마스 리소스팩 + 데이터팩. 네임스페이스는 `xmas`.

## 리소스팩 — 서버에 걸기

`server.properties`:

```
resource-pack=<릴리스의 Xmas_ResourcePack_v1.zip 다운로드 URL>
resource-pack-sha1=b3325d5773c0fd95a8bfdeed5dac6c22f61a3854
resource-pack-required=false
```

혼자 쓸 때는 zip 을 `.minecraft/resourcepacks/` 에 넣으면 된다.

## 아이템

| 아이템 | 베이스 | 지급 |
|---|---|---|
| 선물상자 철퇴 | `minecraft:mace` | `/function xmas:item/gift_mace` |
| 쿠키 토템 | `minecraft:totem_of_undying` | `/function xmas:item/cookie_totem` |
| 사탕 지팡이 | `minecraft:copper_sword` | `/function xmas:item/candy_cane` |

전부: `/function xmas:item/give_all`

- **선물상자 철퇴** — 공격력 9. 철퇴 내려찍기 그대로. 들고 있으면 점프 강화 I, 처치하면 경험치 1레벨
- **쿠키 토템** — 불사의 토템 상위. 발동하면 바닐라 효과 위에 공중부양 5초 + 신속·점프 강화·힘 30초 + 포만감
- **사탕 지팡이** — 좌클릭 그랩훅(최대 40블록). 매달린 중 좌클릭으로 놓으면 관성이 남는다

바닐라 텍스처를 덮어쓰지 않는다. `minecraft:item_model` 컴포넌트로만 구분하므로 야생에서 주운 메이스·토템·구리 검은 그대로다.

## 던전

`/function xmas:dungeon/give_all` — 소환기 2종 + 금고 2종을 아이템으로 준다. 설치하면 설정이 블록에 들어간다.
열쇠는 `/function xmas:dungeon/keys`.

- 소환기: 양털 좀비 / 빨간 옷 스켈레톤 / 산타 브리즈. 클리어하면 금고 열쇠
- 강화 소환기: 몹에 저항 I + 힘 II 영구. 클리어하면 강화 금고 열쇠
- 금고: 황금당근 40 / 스테이크 30 / 에메랄드 20 / 다이아 5 / 마법황금사과 5
- 강화 금고: 에메랄드 55 / 황금당근 15 / 마법황금사과 10 / 쿠키토템 10 / 사탕지팡이 5 / 철퇴 5

## 데이터팩

데이터팩은 월드 폴더의 `datapacks/` 에 넣고 `/reload`.

> 같은 `xmas` 네임스페이스를 쓰는 다른 데이터팩과 같이 켜면 `xmas:load` / `xmas:tick` 이 충돌한다.
