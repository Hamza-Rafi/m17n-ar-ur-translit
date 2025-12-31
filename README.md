# Arabic and Urdu Transliteration Keymaps

As I do not like the existing translit keymaps in m17n, here is my own with keys that make sense to me.

## Installation

1. Install dependencies:

```bash
paru -S fcitx5 fcitx5-configtool fcitx5-m17n
```

2. Add to your env variables (in `~/.config/environment.d/fcitx.conf` or your compositor's config):

```bash
GTK_IM_MODULE="fcitx"
QT_IM_MODULE="fcitx"
XMODIFIERS="@im=fcitx"
```

3. Clone this repo to `~/.m17n.d/` and restart fcitx5:

```bash
git clone https://github.com/Hamza-Rafi/m17n-ar-ur-translit.git ~/.m17n.d/

# Restart fcitx5:
fcitx5 -rd
```

4. Add input methods in `fcitx5-configtool` -> search for `m17n` -> add `ar-translit-hamza` and `ur-translit-hamza`

## Mappings

| Arabic |              | Key         |     | Urdu |               | Key             |
| ------ | ------------ | ----------- | --- | ---- | ------------- | --------------- |
| ا      | alif         | `a`         |     | ا    | alif          | `a`             |
| ب      | ba           | `b`         |     | ب    | be            | `b`             |
|        |              |             |     | پ    | pe            | `p`             |
| ت      | ta           | `t`         |     | ت    | te            | `t`             |
|        |              |             |     | ٹ    | Te            | `T`             |
| ث      | tha          | `c`         |     | ث    | se            | `c`             |
| ج      | jim          | `j`         |     | ج    | jim           | `j`             |
|        |              |             |     | چ    | che           | `ch`            |
| ح      | Haa          | `H`         |     | ح    | baṛi he       | `H`             |
| خ      | kha          | `x`         |     | خ    | khe           | `x`             |
| د      | dal          | `d`         |     | د    | dal           | `d`             |
|        |              |             |     | ڈ    | Dal           | `D`             |
| ذ      | dhal         | `dh`        |     | ذ    | zal           | `dh`            |
| ر      | ra           | `r`         |     | ر    | re            | `r`             |
|        |              |             |     | ڑ    | Re            | `R`             |
| ز      | za           | `z`         |     | ز    | ze            | `z`             |
|        |              |             |     | ژ    | zhe           | `zh`            |
| س      | sin          | `s`         |     | س    | sin           | `s`             |
| ش      | shin         | `sh`        |     | ش    | shin          | `sh`            |
| ص      | Sad          | `S`         |     | ص    | suad          | `S`             |
| ض      | Dad          | `D`         |     | ض    | zuad          | `.D`            |
| ط      | Ta           | `T`         |     | ط    | toe           | `.T`            |
| ظ      | Za           | `Z`         |     | ظ    | zoe           | `Z`             |
| ع      | ain          | `.3`        |     | ع    | ain           | `.3`            |
| غ      | ghain        | `gh`        |     | غ    | ghain         | `G`             |
| ف      | fa           | `f`         |     | ف    | fe            | `f`             |
| ق      | qaf          | `q`         |     | ق    | qaf           | `q`             |
| ك      | kaf          | `k`         |     | ک    | kaf           | `k`             |
|        |              |             |     | گ    | gaf           | `g`             |
| ل      | lam          | `l`         |     | ل    | lam           | `l`             |
| م      | mim          | `m`         |     | م    | mim           | `m`             |
| ن      | nun          | `n`         |     | ن    | nun           | `n`             |
|        |              |             |     | ں    | nun ghunna    | `N`             |
| ه      | ha           | `h`         |     | ہ    | choti he      | `h`             |
| ة      | ta marbuta   | `.h` `.t`   |     | ۃ    | gol ta        | `.h`            |
|        |              |             |     | ھ    | do-chashmi he | `hh`            |
| و      | waw          | `w` `o` `u` |     | و    | wao           | `w` `o` `u` `v` |
| ي      | ya           | `y` `i`     |     | ی    | choti ye      | `y` `i`         |
| ى      | alif maqsura | `v`         |     | ے    | bari ye       | `e`             |

### Hamza variants (both)

| Key  | Output | Name                  |
| ---- | ------ | --------------------- |
| `aa` | آ      | alif madda - aa       |
| `A`  | أ      | hamza on alif - ʾa    |
| `I`  | إ      | hamza under alif - ʾi |
| `.2` | ء      | hamza alone - ʾ       |
| `W`  | ؤ      | hamza on waw - ʾu     |
| `Y`  | ئ      | hamza on ya - ʾi      |

### Harakat (both)

| Key | Output | Name      |
| --- | ------ | --------- |
| `;` | َ      | fatha - a |
| `'` | ِ      | kasra - i |
| `#` | ُ      | damma - u |
| `[` | ْ      | sukun     |
| `]` | ّ      | shadda    |
| `-` | ـ      | tatwil    |

### Numbers (both)

`0-9` → `٠-٩`

### Punctuation (both)

| Key  | Output |
| ---- | ------ |
| `?`  | ؟      |
| `,`  | ،      |
| `.`  | ۔      |
| `<<` | «      |
| `>>` | »      |

## Tips

Use backtick to break digraphs: `s`h` → سه (sin + he) instead of ش (shin)
