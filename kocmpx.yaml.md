`KO CMPX` 포네마이저의 설정파일인 `kocmpx.yaml`을 서술합니다.

# 파일 전문

기본 설정으로 작성 되었습니다.

```yaml
isUseInitalC: true
isUseInitalChangeCV: true
isUseInitalCV: true
isUseNGC: true
isUseForeignConsonants: false
initalC:
  ㄴ: [n, 25]
  ㅁ: [m, 25]
  ㄹ: [l, 25]
  ㅅ: [s, 100]
  ㅆ: [ss, 160]
initalChangeCV:
  ㄱ: k
  ㄷ: t
  ㅂ: p
initalCV:
  ㅎ: h
firstForeignConsonants: []
endPhoneme: [R, H]
semiVowelLength:
  Y: 50
  W: 50
  eu: 50
overrideVC:
  k: [ㅋ, ㄲ]
  p: [ㅍ, ㅃ]
  t: [ㅌ, ㄸ, ㅉ, ㅊ]
firstConsonants:
  ㄱ: g
  ㄴ: n
  ㄷ: d
  ㄹ: r
  ㅁ: m
  ㅂ: b
  ㅅ: s
  ㅇ: ''
  ㅈ: j
  ㅊ: ch
  ㅋ: k
  ㅌ: t
  ㅍ: p
  ㅎ: h
  ㄲ: kk
  ㄸ: tt
  ㅃ: pp
  ㅆ: ss
  ㅉ: jj
  null: ''
middleShortVowels:
  ㅏ: a
  ㅣ: i
  ㅜ: u
  ㅐ: e
  ㅔ: e
  ㅗ: o
  ㅡ: eu
  ㅓ: eo
middleDiphthongVowels:
  ㅑ: [ya, _Ya, Y, a]
  ㅕ: [yeo, _Yeo, Y, eo]
  ㅛ: [yo, _Yo, Y, o]
  ㅠ: [yu, _Yu, Y, u]
  ㅖ: [ye, _Ye, Y, e]
  ㅒ: [ye, _Ye, Y, e]
  ㅘ: [wa, _Wa, W, a]
  ㅟ: [wi, _Wi, W, i]
  ㅝ: [wo, _Wo, W, eo]
  ㅙ: [we, _We, W, e]
  ㅚ: [we, _We, W, e]
  ㅞ: [we, _We, W, e]
  ㅢ: [ui, _ui, eu, i]
lastConsonants:
  ㄱ: [k, '']
  ㄲ: [k, '']
  ㄳ: [k, '']
  ㄴ: [n, 2]
  ㄵ: [n, 2]
  ㄶ: [n, 2]
  ㄷ: [t, 1]
  ㄹ: [l, 4]
  ㄺ: [k, '']
  ㄻ: [m, 1]
  ㄼ: [l, 4]
  ㄽ: [l, 4]
  ㄾ: [l, 4]
  ㄿ: [p, 1]
  ㅀ: [l, 4]
  ㅁ: [m, 1]
  ㅂ: [p, 1]
  ㅄ: [p, 1]
  ㅅ: [t, 1]
  ㅆ: [t, 1]
  ㅇ: [ng, 3]
  ㅈ: [t, 1]
  ㅊ: [t, 1]
  ㅋ: [k, '']
  ㅌ: [t, 1]
  ㅍ: [p, 1]
  ㅎ: [t, 1]
  ' ': ['', '']
  null: ['', '']
foreignLastConsonants: {}
```

# 각 키들의 설명

키의 타입은 `C#` 기준으로 적었습니다.

## `is~`

|            키            |  타입  | 기본 값 | 설명                                                   |
| :----------------------: | :----: | :-----: | :----------------------------------------------------- |
|      `isUseInitalC`      | `bool` | `true`  | `- C` 에일리어스 사용 여부입니다.                      |
|  `isUseInitalChangeCV`   | `bool` | `true`  | 일부 `CV` 에일리어스가 어두에 올 경우 변화 여부입니다. |
|     `isUseInitalCV`      | `bool` | `true`  | `- CV` 에일리어스 사용 여부입니다.                     |
|        `isUseNGC`        | `bool` | `true`  | 받침 `ㅇ(NG)`를 자음 취급 할지 여부입니다.             |
| `isUseForeignConsonants` | `bool` | `false` | 외국어 자음을 사용할지에 대한 여부입니다.              |

## initalC

- 형식 : `한글자음: [음소표기, 기본길이]`
- 타입 : `Dictionary<string, string[]>`
- 기본값

```yaml
initalC:
  ㄴ: [n, 25]
  ㅁ: [m, 25]
  ㄹ: [l, 25]
  ㅅ: [s, 100]
  ㅆ: [ss, 160]
```

`-C` 에일리어스를 적는 부분입니다.

만약, `isUseInitalC` 의 값이 `false` 일 경우, 값이 적혀있더라도 무시됩니다.

## initalChangeCV

- 형식 : `한글자음: 음소표기`
- 타입 : `Dictionary<string, string>`
- 기본값

```yaml
initalChangeCV:
  ㄱ: k
  ㄷ: t
  ㅂ: p
```

일부 `CV` 에일리어스가 어두에 올 경우 변화 되는 자음을 적는 부분입니다.

만약, `isUseInitalChangeCV` 의 값이 `false` 일 경우, 값이 적혀있더라도 무시됩니다.

## initalCV

- 형식 : `한글자음: 음소표기`
- 타입 : `Dictionary<string, string>`
- 기본값

```yaml
initalCV:
  ㅎ: h
```

`- CV` 에일리어스를 적는 부분입니다.

만약, `isUseInitalCV` 의 값이 `false` 일 경우, 값이 적혀있더라도 무시됩니다.

## firstForeignConsonants

- 형식 : `[음소표기]`
- 타입 : `string[]`
- 기본값

```yaml
firstForeignConsonants: []
```

외국어 자음을 적는 부분입니다.

만약, `isUseForeignConsonants` 의 값이 `false` 일 경우, 값이 적혀있더라도 무시됩니다.

## endPhoneme

- 형식 : `[음소표기]`
- 타입 : `string[]`
- 기본값

```yaml
endPhoneme: [R, H]
```

어미숨 음소를 적는 부분입니다.

만약, `option_sepcial` 리스트를 녹음 하셨다면 `[R, H]` 부분을 `[R, H, GS, Rb, B, ~, K, T, P]` 로 바꿔주세요.

## semiVowelLength

- 형식 : `음소표기: 반모음길이`
- 타입 : `Dictionary<string, int>`
- 기본값

```yaml
semiVowelLength:
  Y: 50
  W: 50
  eu: 50
```

반모음의 길이를 적는 부분입니다.

값은 틱 기준입니다.

## overrideVC

- 형식 : `음소표기: [한글자음]`
- 타입 : `Dictionary<string, string[]>`
- 기본값

```yaml
overrideVC:
  k: [ㅋ, ㄲ]
  p: [ㅍ, ㅃ]
  t: [ㅌ, ㄸ, ㅉ, ㅊ]
```

`VC` 음소를 통합하는 부분입니다.

`[한글자음]` 부분에 적혀있는 자음은 무조건 키로 `VC` 가 생성됩니다.

예시를 들자면, `ㅊ` 의 `VC` 는 원래 `a ch` 이지만, 기본값에서 `t` 부분에 적혀있기 때문에 `a t` 으로 생성됩니다.

## firstConsonants

- 형식 : `한글자음: 음소표기`
- 타입 : `Dictionary<string, string>`
- 기본값

```yaml
firstConsonants:
  ㄱ: g
  ㄴ: n
  ㄷ: d
  ㄹ: r
  ㅁ: m
  ㅂ: b
  ㅅ: s
  ㅇ: ''
  ㅈ: j
  ㅊ: ch
  ㅋ: k
  ㅌ: t
  ㅍ: p
  ㅎ: h
  ㄲ: kk
  ㄸ: tt
  ㅃ: pp
  ㅆ: ss
  ㅉ: jj
  null: ''
```

자음의 표기법을 적는 부분입니다.

`null` 부분이 없으면 포네마이저가 정상 작동하지 않을 수 있으니, 지우지 않도록 유의해주세요.

## middleShortVowels

- 형식 : `한글모음: 음소표기`
- 타입 : `Dictionary<string, string>`
- 기본값

```yaml
middleShortVowels:
  ㅏ: a
  ㅣ: i
  ㅜ: u
  ㅐ: e
  ㅔ: e
  ㅗ: o
  ㅡ: eu
  ㅓ: eo
```

기본적인 단모음의 표기법을 적는 부분입니다.

만약, `option_vowel`을 녹음하셨다면 `ㅐ: e` 부분을 `ㅐ: ae` 로 바꿔주시고,<br/>
`ㅓ` 밑에 아래 내용을 추가해주세요.

```yaml
ㅚ: oe
ㅟ: uy
```

## middleDiphthongVowels

- 형식 : `한글모음: [로마자표기, 이어지는이중모음표기, 반모음, 단모음]`
- 타입 : `Dictionary<string, string[]>`
- 기본값

```yaml
middleDiphthongVowels:
  ㅑ: [ya, _Ya, Y, a]
  ㅕ: [yeo, _Yeo, Y, eo]
  ㅛ: [yo, _Yo, Y, o]
  ㅠ: [yu, _Yu, Y, u]
  ㅖ: [ye, _Ye, Y, e]
  ㅒ: [ye, _Ye, Y, e]
  ㅘ: [wa, _Wa, W, a]
  ㅟ: [wi, _Wi, W, i]
  ㅝ: [wo, _Wo, W, eo]
  ㅙ: [we, _We, W, e]
  ㅚ: [we, _We, W, e]
  ㅞ: [we, _We, W, e]
  ㅢ: [ui, _ui, eu, i]
```

이중모음을 적는 부분입니다.

만약, `option_vowel`을 녹음하셨다면 `ㅒ: [ye, _Ye, Y, e]` 부분을 `ㅒ: [yae, _Yae, Y, ae]` 로, `ㅙ: [we, _We, W, e]` 부분을 `ㅙ: [wae, _Wae, W, ae]` 로 바꿔주세요.

## lastConsonants

- 형식 : `한글받침: [음소표기, cbnn식모음접미사]`
- 타입 : `Dictionary<string, string[]>`
- 기본값

```yaml
lastConsonants:
  ㄱ: [k, '']
  ㄲ: [k, '']
  ㄳ: [k, '']
  ㄴ: [n, 2]
  ㄵ: [n, 2]
  ㄶ: [n, 2]
  ㄷ: [t, 1]
  ㄹ: [l, 4]
  ㄺ: [k, '']
  ㄻ: [m, 1]
  ㄼ: [l, 4]
  ㄽ: [l, 4]
  ㄾ: [l, 4]
  ㄿ: [p, 1]
  ㅀ: [l, 4]
  ㅁ: [m, 1]
  ㅂ: [p, 1]
  ㅄ: [p, 1]
  ㅅ: [t, 1]
  ㅆ: [t, 1]
  ㅇ: [ng, 3]
  ㅈ: [t, 1]
  ㅊ: [t, 1]
  ㅋ: [k, '']
  ㅌ: [t, 1]
  ㅍ: [p, 1]
  ㅎ: [t, 1]
  ' ': ['', '']
  null: ['', '']
```

받침을 적는 부분입니다.

`' ': ['', '']`과, `null: ['', '']` 부분이 없을 경우, 포네마이저가 정상 작동하지 않을 수 있으니, 지우지 말아주세요.

## foreignLastConsonants

- 형식 : `외국어받침: [음소표기, cbnn식모음접미사]`
- 타입 : `Dictionary<string, string[]>`
- 기본값

```yaml
foreignLastConsonants: {}
```

외국어 받침을 적는 부분입니다.

만약, `option_vowel`을 녹음하셨다면, `foreignLastConsonants: {}` 을 `foreignLastConsonants: {er: [er, 4]}` 으로 수정해주세요.
