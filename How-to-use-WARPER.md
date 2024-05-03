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

# Console
## Info
| Command      | Description             |
| ------------ | ----------------------- |
| show info    | Show basic account info |
| show chat    | Show chat list          |
| show channel | Show channel list       |
| show unread  | Show notifications      |
| show cookie  | Show cookies            |
| show address | Show connected address  |

**Example:**

**Show basic account info**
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

## Settings
| Command      | Description             |
| ------------ | ----------------------- |
| add {cookie} | Add account by cookie   |
| del {number} | Delete account by index |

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
warpcast > follow 696969
followers/following/user? > following
boskubabi follow jacob success
boskubabi follow lght.eth success
boskubabi follow gami success
```
**Follow followers/following from username**
```
warpcast > follow ciniz
followers/following/user? > followers
boskubabi follow jacob success
boskubabi follow lght.eth success
boskubabi follow gami success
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
boskubabi unfollow lght.eth success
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
warpcast > unfollow 696969
followers/following/user? > following
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
```
**Unfollow followers/following from username**
```
warpcast > unfollow ciniz
followers/following/user? > followers
boskubabi unfollow jacob success
boskubabi unfollow lght.eth success
boskubabi unfollow gami success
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
warpcast/auto/comment >
ciniz 0xea05463228feda66d9d3785dc7d495a09ab9774f
ciniz has to wait for allowance to reset

once it resets, ciniz will mint your nfts and tip you more degen and enjoy

we are so early
boskubabi like success
boskubabi follow ciniz success
boskubabi recast success : 0x581122b68d5be972b4908291ef0485950d295e68
boskubabi mint not detected
```
**Auto like, comment, recast, follow, mint from channel**
```
warpcast > auto /base
warpcast/auto/comment >
base 0xf2697fe679b48896a7850ae307b4e6a9ae86f68c
Join the new /base-builds channel and earn rewards from @rounds

We want to see what you're building on Base. No project is too big or small, technical or creative. Projects can be completed or work-in-progress.

Start posts with “This week I built” from Friday to Monday to be eligible for 2 ETH in weekly rewards.
boskubabi like success
boskubabi follow base success
boskubabi recast success : 0x581122b68d5be972b4908291ef0485950d295e68
boskubabi mint not detected
```
**Auto like, comment, recast, follow, mint from keyword**
```
warpcast > auto DEGEN
warpcast/auto/comment >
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
Copy paste cast link then choose these commands:
- like
- comment
- recast
- follow
- unfollow
- mint
- auto

**Example:**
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