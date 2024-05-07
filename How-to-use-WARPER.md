![warper](https://github.com/xrce/xrce/assets/38994110/8d2c28e4-678e-4d37-abea-40b51e7524ea)

# Setup
## Get cookies
1. Open warpcast.com
2. Open devtools (F12)
3. Select Application > Storage > IndexedDB > localforage > keyvaluepairs
5. Choose "auth-token" then copy secret code

## Installation
1. Download repository & unzip
2. Open warper folder
3. Type ```pip install .```

## Usage
```
python -m warper
```
**Or**
```
python -m warper {commands}
```
**Example:**

**Run warper console**
```
python -m warper
warpcast >
```
**Run command from console**
```
python -m warper show info
╒══════╤════════════╤═════════════════════════╤══════════╤═════════════╤═════════════╕
│   No │ Username   │ Email                   │   UserID │   Followers │   Following │
╞══════╪════════════╪═════════════════════════╪══════════╪═════════════╪═════════════╡
│    1 │ urfuturebf │ bangcaplok@gmail.com    │   390730 │         253 │         198 │
│    2 │ mwah       │ bangjabrig241@gmail.com │   390745 │         250 │         175 │
│    3 │ boskubabi  │ barbarkang909@gmail.com │   390750 │         250 │         198 │
│    4 │ selinux    │ bibiraja28@gmail.com    │   390830 │         242 │         218 │
╘══════╧════════════╧═════════════════════════╧══════════╧═════════════╧═════════════╛
```
**Auto from txt file**
```
python -m warper -l list.txt -c like
manan 0x2e3c92e8134be6e15d6aaede1d9dceb09038c714
hilarious!

urfuturebf like success
mwah like success
boskubabi like success
selinux like success

yangwao 0x7ddeac2e94d2b9c3c62e50b0e3157deddeaab0b3
https://wizard.openzeppelin.com/ ?

urfuturebf like success
mwah like success
boskubabi like success
selinux like success
```

# Console
## Info
| Command      | Description             |
| ------------ | ----------------------- |
| show config  | Show warper config      |
| show info    | Show account basic info |
| show chat    | Show chat list          |
| show channel | Show channel list       |
| show unread  | Show notifications      |
| show cookie  | Show cookies            |
| show address | Show connected address  |
| show balance | show wallet balance     |

**Example:**

**Show warper config**
```
warpcast > show config
╒═══════════╤═════════╕
│ Config    │ Value   │
╞═══════════╪═════════╡
│ min-delay │ 2       │
│ max-delay │ 10      │
│ min-degen │ 5       │
│ max-degen │ 20      │
│ fast-mode │ false   │
╘═══════════╧═════════╛
```
**Show account basic info**
```
warpcast > show info
╒══════╤════════════╤═════════════════════════╤══════════╤═════════════╤═════════════╕
│   No │ Username   │ Email                   │   UserID │   Followers │   Following │
╞══════╪════════════╪═════════════════════════╪══════════╪═════════════╪═════════════╡
│    1 │ urfuturebf │ bangcaplok@gmail.com    │   390730 │         253 │         198 │
│    2 │ mwah       │ bangjabrig241@gmail.com │   390745 │         250 │         175 │
│    3 │ boskubabi  │ barbarkang909@gmail.com │   390750 │         250 │         198 │
│    4 │ selinux    │ bibiraja28@gmail.com    │   390830 │         242 │         218 │
╘══════╧════════════╧═════════════════════════╧══════════╧═════════════╧═════════════╛
```
**Show chat list**
```
warpcast > show chat
╒═══════════╤════════════════╤════════════════╤══════════════════════════════════════╕
| Username  │ Chat           │   Participants │ ChatID                               │
╞═══════════╪════════════════╪════════════════╪══════════════════════════════════════╡
| boskubabi │ SGB × WARPCAST │            283 │ 6cc83d8326bf9841201c17e6188fce4bd2f0 │
╘═══════════╧════════════════╧════════════════╧══════════════════════════════════════╛
```
**Show channel list**
```
warpcast > show channel
╒═══════════════════╤══════════════════════╤═════════════╤═════════════════════════════╕
│ Channel           │ Name                 │   Followers │ Usernames joined            │
╞═══════════════════╪══════════════════════╪═════════════╪═════════════════════════════╡
│ /base             │ Base                 │      636675 │ urfuturebf, mwah, boskubabi │
│ /bounties         │ Bounties             │       16425 │ urfuturebf, mwah, boskubabi │
│ /degen            │ Degen                │      224805 │ urfuturebf, mwah, boskubabi │
│ /based-management │ Based Management     │        5612 │ mwah, boskubabi             │
│ /solana-defi      │ solana-defi          │         982 │ mwah, boskubabi             │
╘═══════════════════╧══════════════════════╧═════════════╧═════════════════════════════╛
```
**Show notifications**
```
warpcast > show unread
╒══════╤════════════╤════════════════╤════════╤═══════════╕
│   No │ Username   │   Notification │   Chat │   Channel │
╞══════╪════════════╪════════════════╪════════╪═══════════╡
│    1 │ urfuturebf │              6 │      0 │       320 │
│    2 │ mwah       │             17 │      0 │       307 │
│    3 │ boskubabi  │              8 │      0 │       130 │
│    4 │ selinux    │              4 │      0 │       122 │
╘══════╧════════════╧════════════════╧════════╧═══════════╛
```
**Show cookies**
```
warpcast > show cookie
╒══════╤════════════╤═══════════════════════════════╕
│   No │ Username   │ Cookie                        │
╞══════╪════════════╪═══════════════════════════════╡
│    1 │ urfuturebf │ MK-uJDz2vgsxAsyON+QyR8oC6S+== │
│    2 │ mwah       │ MK-VkC+l0OWT6KhR4VIPcXCX0B+== │
│    3 │ boskubabi  │ MK-W+xUtTOK8uClGZotPUIbK0jj== │
│    4 │ selinux    │ MK-lbiX/lu4iP+LgSqP4fs32jJ/== │
╘══════╧════════════╧═══════════════════════════════╛
```
**Show connected address**
```
warpcast > show address
╒══════╤════════════╤═══════════════════════════════╤═══════════════════════════════╕
│   No │ Username   │ Custody Address               │ Connected Address             │
╞══════╪════════════╪═══════════════════════════════╪═══════════════════════════════╡
│    1 │ urfuturebf │ 0x2d91bbbd0ac06822c6df14baee3 │ 0x60c81a9cd3cc79fbf1035cddf08 │
│    2 │ mwah       │ 0xb0428db8cb55530d38c5535d87d │ 0x384f77060a380ee652884fbc48a │
│    3 │ boskubabi  │ 0xa459095976621b506d8bdb9bed6 │ 0x8f21a0564263673211064558b14 │
│    4 │ selinux    │ 0x588ee182d764c94fa6b28e5f167 │ 0x594b2c1d2b3da2e43bd60421f49 │
╘══════╧════════════╧═══════════════════════════════╧═══════════════════════════════╛
```
**Show wallet balance**
```
warpcast > show balance
╒══════╤════════════╤══════════════════════════╤══════════════════════════╕
│   No │ Username   │ Custody Address          │ Connected Address        │
╞══════╪════════════╪══════════════════════════╪══════════════════════════╡
│    1 │ urfuturebf │ 0.000001910283447638 ETH │ 0.000006720170791577 ETH │
│    2 │ mwah       │ 0.000001933394604052 ETH │ 0.00001636575864503 ETH  │
│    3 │ boskubabi  │ 0.000005951562621751 ETH │ 0.000007063762738948 ETH │
│    4 │ selinux    │ 0.000009930329084048 ETH │ 0.000007005564224224 ETH │
╘══════╧════════════╧══════════════════════════╧══════════════════════════╛
```

## Settings
| Command                 | Description             |
| ----------------------- | ----------------------- |
| add {cookie}            | Add account by cookie   |
| del {number}            | Delete account by index |
| config {config} {value} | Edit warper config      |

**Example:**

**Add account by cookie**
```
warpcast > add MK-Z/+gM4CA==
boskubabi add success
```
**Delete account by index**
```
warpcast > del 1
boskubabi delete success
```
**Edit warper config**
```
warpcast > config max-delay 2
max-delay change success
```

## Cast
| Command     | Description           |
| ----------- | --------------------- |
| cast        | Cast custom text      |
| cast random | Cast random from list |

**Example:**

**Cast custom text**
```
warpcast > cast
warpcast/cast > LFG 🔥🔥🔥
boskubabi cast success : 0xb5e2a0c8413cf1b08ee90eaee5ddafe653536914
```
**Cast random from list**
```
warpcast > cast random
boskubabi cast success : 0xb5e2a0c8413cf1b08ee90eaee5ddafe653536914
```

## Follow
| Command           | Description                              |
| ----------------- | ---------------------------------------- |
| follow {fid}      | Follow followers/following from fid      |
| follow {username} | Follow followers/following from username |
| follow {chat}     | Follow chat members                      |
| follow {channel}  | Follow channel followers                 |

**Example:**

**Follow followers/following from fid**
```
warpcast > follow 696969 following
boskubabi follow jacob success
boskubabi follow lght.eth success
boskubabi follow gami success
```
```
warpcast > follow 696969 followers
boskubabi follow jacob success
boskubabi follow lght.eth success
boskubabi follow gami success
```
```
warpcast > follow 696969
urfuturebf follow jacob success
mwah follow jacob success
boskubabi follow jacob success
```
**Follow followers/following from username**
```
warpcast > follow ciniz following
boskubabi follow jacob success
boskubabi follow lght.eth success
boskubabi follow gami success
```
```
warpcast > follow ciniz followers
boskubabi follow jacob success
boskubabi follow lght.eth success
boskubabi follow gami success
```
```
warpcast > follow ciniz
urfuturebf follow ciniz success
mwah follow ciniz success
boskubabi follow ciniz success
```
**Follow chat members**
```
warpcast > follow 6cc83d8326bf9841201c17e6188fce4bd2f0
boskubabi follow jacob success
boskubabi follow lght.eth success
boskubabi follow gami success
```
**Follow channel followers**
```
warpcast > follow /airdropfind
boskubabi follow jacob success
boskubabi follow lght.eth success
boskubabi follow gami success
```

## Unfollow
| Command             | Description                                |
| ------------------- | ------------------------------------------ |
| unfollow not follow | Unfollow not follow back                   |
| unfollow mass       | Mass unfollow                              |
| unfollow {fid}      | Unfollow followers/following from fid      |
| unfollow {username} | Unfollow followers/following from username |
| unfollow {chat}     | Unfollow chat members                      |
| unfollow {channel}  | Unfollow channel followers                 |

**Example:**

**Unfollow not follow back**
```
warpcast > unfollow not follow
boskubabi unfollow jacob success
boskubabi unfollow lght.eth followed each other
boskubabi unfollow gami success
```
**Mass unfollow**
```
warpcast > unfollow mass
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
```
**Unfollow followers/following from fid**
```
warpcast > unfollow 696969 following
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
```
```
warpcast > unfollow 696969 followers
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
```
```
warpcast > unfollow 696969
urfuturebf unfollow jacob success
mwah unfollow jacob success
boskubabi unfollow jacob success
```
**Unfollow followers/following from username**
```
warpcast > unfollow ciniz following
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
```
```
warpcast > unfollow ciniz followers
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
```
```
warpcast > unfollow ciniz
urfuturebf unfollow ciniz success
mwah unfollow ciniz success
boskubabi unfollow ciniz success
```
**Unfollow chat members**
```
warpcast > unfollow 6cc83d8326bf9841201c17e6188fce4bd2f0
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
```
**Unfollow channel followers**
```
warpcast > unfollow /airdropfind
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
```

## Delete
| Command     | Description                |
| ----------- | -------------------------- |
| delete cast | Mass delete cast from user |
| delete like | Mass delete like from user |

**Example:**

**Mass delete cast from user**
```
warpcast > delete cast
boskubabi delete cast success : 0x6909f0866eda7b7f17582908acaeaf8a0729996f
boskubabi delete cast success : 0x82e7a503002235b8e806952629405934055e1375
boskubabi delete cast success : 0x7961f2bafe2432e087d6162d0c666ac060341640
```
**Mass delete like from user**
```
warpcast > delete like
boskubabi delete like success : 0x254f2ece7eb3584cc0ad4b07bb62bf4726d6d647
boskubabi delete like success : 0xfa241ac8b9bf8fd418da2f352a6875c3737e6e75
boskubabi delete like success : 0x18a0e2857b8e546f28044ba28d336481f6421125
```

## Auto
| Command        | Description                                           |
| -------------- | ----------------------------------------------------- |
| auto           | Auto like, comment, recast, follow, mint dari feed    |
| auto {channel} | Auto like, comment, recast, follow, mint dari channel |
| auto {keyword} | Auto like, comment, recast, follow, mint dari keyword |

**Example:**

**Auto like, comment, recast, follow, mint from feed**
```
warpcast > auto
warpcast/auto > like follow comment recast
warpcast/auto/comment > 🔥🔥🔥
ciniz 0xea05463228feda66d9d3785dc7d495a09ab9774f
ciniz has to wait for allowance to reset

once it resets, ciniz will mint your nfts and tip you more degen and enjoy

we are so early
boskubabi follow ciniz success
boskubabi like success
boskubabi comment success : 0xf450be37d36c45e90a8df61b4e000d2fa3388679
boskubabi recast success : 0x581122b68d5be972b4908291ef0485950d295e68
```
**Auto like, comment, recast, follow, mint from channel**
```
warpcast > auto /base
warpcast/auto > like follow comment recast
warpcast/auto/comment > 🔥🔥🔥
base 0xf2697fe679b48896a7850ae307b4e6a9ae86f68c
Join the new /base-builds channel and earn rewards from @rounds

We want to see what you're building on Base. No project is too big or small, technical or creative. Projects can be completed or work-in-progress.

Start posts with “This week I built” from Friday to Monday to be eligible for 2 ETH in weekly rewards.
boskubabi follow base success
boskubabi like success
boskubabi comment success : 0x41998bff7433897193e41ae9d50020a3eed14d85
boskubabi recast success : 0x581122b68d5be972b4908291ef0485950d295e68
```
**Auto like, comment, recast, follow, mint from keyword**
```
warpcast > auto DEGEN
warpcast/auto > like follow comment recast
warpcast/auto/comment > 🔥🔥🔥
karsomilargo 0xb947ffc9db515d3112343e743feb5c01de5e1a3c
Like, recast and comment

100 $degen
200 $degen
300 $degen
400 $degen
500 $degen

boskubabi follow karsomilargo success
boskubabi like success
boskubabi $DEGEN success : 0xa4e99d307ae6e9fb29e2ef5e8bec12c3083ffa48
boskubabi recast success : 0xbb9fa1bc90251b8dfad9f180ae8deab03ac12b5d
```
## Auto task from link
Paste link warpcast, pilih task berikut:
- like
- comment
- recast
- follow
- unfollow
- mint
- auto

**Example:**

**Warpcast post**
```
warpcast > https://warpcast.com/zafgod/0x12da9277
zafgod/0x12da9277 > auto
zafgod/0x12da9277/comment > 🔥🔥🔥
boskubabi like success
boskubabi comment success : 0x064c40ac22d7bd7341da004d3721487f9853ebee
boskubabi follow success
boskubabi recast success : 0x55f88054e16229579e9138eaf3fa9ca3c8b38ef9
boskubabi mint success
```

**Warpcast user**
```
warpcast > https://warpcast.com/ciniz
ciniz > like follow comment recast
ciniz/comment > 🔥🔥🔥
ciniz 0x92003b3649ff84382c9062f7141567abecdba7fd
tequila

boskubabi follow ciniz success
boskubabi like success
boskubabi comment success : 0xcc808345df1d0b6409a5976a32029d76cf2d9f1d
boskubabi recast success : 0x62af3decac75b0fd2d22cc4cd30058f64e8a60c6

ciniz 0xaab6d5bdbce576d5521a6c037570c3df10b1a10e
what if ticker tn100x is the next 100x

reply to this cast for a surprise

boskubabi follow ciniz success
boskubabi like success
boskubabi comment success : 0x55f88054e16229579e9138eaf3fa9ca3c8b38ef9
boskubabi recast success : 0xc93888a9a9a70e2fc9bcf72dd67b3f0d74a13f6b
```