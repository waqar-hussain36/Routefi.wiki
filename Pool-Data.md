# Collect Data From CMC    
## Candles Data From Document        
**Source:** Derived from CMC Documentation            
**Method:** GET   
**API:**     
```
https://pro-api.coinmarketcap.com/v4/dex/pairs/ohlcv/historical
```
**Response:**  
```
[
{
"24h_no_of_buys": 0,
"24h_no_of_sells": 0,
"24h_volume_quote_asset": 0,
"base_asset_contract_address": "string",
"base_asset_id": "string",
"base_asset_name": "string",
"base_asset_symbol": "string",
"base_asset_ucid": "string",
"buy_tax": 0,
"contract_address": "string",
"created_at": "2025-03-17T09:03:26Z",
"date_launched": "2025-03-17T09:03:26Z",
"dex_id": "string",
"dex_slug": "string",
"holders": 0,
"last_updated": "2025-03-17T09:03:26Z",
"name": "string",
"network_id": "string",
"network_slug": "string",
"num_transactions_24h": 0,
"percent_pooled_base_asset": 0,
"pool_base_asset": 0,
"pool_created": "2025-03-17T09:03:26Z",
"pool_quote_asset": 0,
"quote_asset_contract_address": "string",
"quote_asset_id": "string",
"quote_asset_name": "string",
"quote_asset_symbol": "string",
"quote_asset_ucid": "string",
"quotes": [
{
"quote": [
{
"24h_buy_volume": 0,
"24h_sell_volume": 0,
"close": 0,
"convert_id": "string",
"high": 0,
"last_updated": "string",
"low": 0,
"open": 0,
"volume": 0
}
],
"time_close": "string",
"time_open": "string"
}
],
"security_scan": [
{
"aggregated": {
"contract_verified": true,
"honeypot": true
},
"third_party": {
"airdrop_scam": true,
"anti_whale": true,
"anti_whale_modifiable": true,
"blacklisted": true,
"can_take_back_ownership": true,
"cannot_buy": true,
"cannot_sell_all": true,
"external_call": true,
"hidden_owner": true,
"honeypot": true,
"in_dex": true,
"mintable": true,
"open_source": true,
"owner_change_balance": true,
"personal_slippage_modifiable": true,
"proxy": true,
"self_destruct": true,
"slippage_modifiable": true,
"trading_cool_down": true,
"transfer_pausable": true,
"true_token": true,
"trust_list": true,
"whitelisted": true
}
}
],
"sell_tax": 0,
"total_supply_base_asset": 0,
"total_supply_quote_asset": 0
}
]
```

## Candles Data        
**Source:** Derived from CMC inspection      
**Method:** GET   
**Note:** possible values for **type**(1m,5m,15m,30m,1h,4h,8h,12h,1d)    
* Type is used for intervals    
**API:**     
```
https://api.coinmarketcap.com/kline/v3/k-line/candles/14/29448272?reverse-order=false&usd=true&pm=p&type=5m&to=1742289476000&countBack=300
```
**Response:**
```
{
    "data": [
        {
            "time": 1742199600000,
            "open": 0.11877796715689751,
            "high": 0.12280033396032901,
            "low": 0.11371118187534282,
            "close": 0.11672393913074874,
            "volume": 605305.9202917889155554,
            "strTime": "2025-03-17T08:20:00.000Z"
        },
        ..............................
    ],
    "status": {
        "timestamp": "2025-03-18T10:27:42.233Z",
        "error_code": "0",
        "error_message": "SUCCESS",
        "elapsed": "0",
        "credit_count": 0
    }
}
```

## Pool Listing       
**Source:** Derived from CMC inspection      
**Methor:** POST      
**API:** 
```
https://api.coinmarketcap.com/dexer/v3/dexer/multi-pairs
```
**Payload:**
```
"auditPassed": true,
"minLiquidity": 10000,
"page": 1,
"pageSize": 1,
"sortBy": "finalScore",
"sortType": "desc",
"type": "trending"

```

**Response:** 
```
{
    "data": {
        "pageNum": 1,
        "pageSize": 1,
        "total": "12932",
        "hasNextPage": true,
        "lastUpdateTime": "1742293834895",
        "dateTimestamp": "1742293834895",
        "nextPageIndex": "17.309:29448272",
        "pageList": [
            {
                "platformId": 14,
                "dexerPlatformName": "BSC",
                "platformCryptoId": 1839,
                "poolId": "29448272",
                "address": "0x90a54475d512b8f3852351611c38fad30a513491",
                "priceUsd": "0.19102681598582213",
                "priceQuote": "0.000300002921970565",
                "liquidity": "5648586.038122717",
                "marketCap": "191026815.98582214",
                "fdv": "191026815.98582214",
                "reverseOrder": false,
                "poolCreationDate": "1741858573000",
                "riskyItems": 0,
                "attentionItems": 0,
                "securitySubItemCount": 10,
                "securityLevel": "safe",
                "historical": [
                    {
                        "type": "5m",
                        "txs": "87",
                        "volume": "73074.50387684033",
                        "buys": "46",
                        "sells": "41",
                        "priceChange": "0.5410"
                    },
                    {
                        "type": "1h",
                        "txs": "1947",
                        "volume": "3046012.5784798726",
                        "buys": "1083",
                        "sells": "864",
                        "priceChange": "2.3993"
                    },
                    {
                        "type": "4h",
                        "txs": "7350",
                        "volume": "11876080.894601969",
                        "buys": "4005",
                        "sells": "3345",
                        "priceChange": "-3.7782"
                    },
                    {
                        "type": "24h",
                        "txs": "55126",
                        "volume": "92296928.26481563",
                        "buys": "30982",
                        "sells": "24144",
                        "priceChange": "44.1076"
                    }
                ],
                "searchSort": [
                    "17.309",
                    "29448272"
                ],
                "dexerInfo": {
                    "id": 6706,
                    "name": "PancakeSwap v3 (BSC)"
                },
                "baseToken": {
                    "cryptoId": 36041,
                    "name": "mubarak",
                    "symbol": "mubarak",
                    "address": "0x5c85d6c6825ab4032337f11ee92a72df936b46f6",
                    "websiteUrl": "https://www.mubarak-cto.com/",
                    "twitterUrl": "https://twitter.com/mubarak_cto"
                },
                "quoteToken": {
                    "name": "Wrapped BNB",
                    "symbol": "WBNB",
                    "address": "0xbb4cdb9cbd36b01bd1cbaebf2de08d9173bc095c"
                },
                "securityScanResultList": [
                    {
                        "id": 4,
                        "name": "honey_pot",
                        "status": "g"
                    },
                    {
                        "id": 5,
                        "name": "verified",
                        "status": "g"
                    },
                    {
                        "id": 6,
                        "name": "renounced",
                        "status": "g"
                    },
                    {
                        "id": 7,
                        "name": "locked",
                        "status": "g"
                    }
                ],
                "dataCenterUpdateTime": "1742293757000"
            }
        ]
    },
    "status": {
        "timestamp": "2025-03-18T10:30:34.895Z",
        "error_code": "0",
        "error_message": "SUCCESS",
        "elapsed": "0",
        "credit_count": 0
    }
}
```
## Trade History   
**Source:** Derived from CMC inspection      
**Methor:** GET      
**API:** 
```
https://api.coinmarketcap.com/kline/v3/k-line/transactions/14/29448272?reverse-order=false
```
**Response:** 
```
{
    "data": {
        "transactions": [
            {
                "time": "1742207526",
                "type": "buy",
                "priceUsd": 0.12966377189369455,
                "priceQuote": 0.000204356830810769,
                "quoteUsd": 634.4968816518823,
                "amount": 9688.934752728877,
                "totalUsd": 1256.303825670726916235,
                "totalQuote": 1.98,
                "totalQuoteUsd": 1256.303825670726954,
                "liquidPriceUsd": 0.12940565462400638,
                "txn": "0x444b72d3722a740ab78ccd0e9dd5c34748d0c40b927a387ccc13a7b653ea95c7",
                "logId": "711"
            },
            {
                "time": "1742207526",
                "type": "buy",
                "priceUsd": 0.1295902453490688,
                "priceQuote": 0.000204240949162251,
                "quoteUsd": 634.4968816518823,
                "amount": 1077.1591147729637,
                "totalUsd": 139.589313963414124862,
                "totalQuote": 0.22,
                "totalQuoteUsd": 139.589313963414106,
                "liquidPriceUsd": 0.12927360400852253,
                "txn": "0x346591333df9db9a223383314d1966eabb73d5aa4ed43a5a7fc4cc74b3bc8ff4",
                "logId": "230"
            },
            .............................
        ],
        "lastId": "0x9abcf5bf5b9439c0f374044826c0e6d9e450c9aac7a0d80ffea852ecea986554"
    },
    "status": {
        "timestamp": "2025-03-17T10:32:15.901Z",
        "error_code": "0",
        "error_message": "SUCCESS",
        "elapsed": "0",
        "credit_count": 0
    }
}
```

## Token Holders      
**Source:** Derived from CMC inspection      
**Methor:** GET      
**API:** 
```
https://api.coinmarketcap.com/dexer/v3/dexer/holder-data?platform-name=BSC&address=0x5c85d6c6825ab4032337f11ee92a72df936b46f6
```
**Response:**
```
{
    "data": {
        "useV1": true,
        "v1Data": {
            "holderCount": 17105,
            "totalSupply": 1000000000,
            "holders": [
                {
                    "address": "0x1ab4973a48dc892cd9971ece8e01dcc7688f8f23",
                    "tag": "",
                    "isContract": 0,
                    "balance": 30263600.141125042838,
                    "percent": 3.03,
                    "price": 0.122863592856562970000000,
                    "tokenCreator": false,
                    "isLocked": 0
                },
                {
                    "address": "0x90a54475d512b8f3852351611c38fad30a513491",
                    "tag": "PancakeV3",
                    "isContract": 1,
                    "balance": 24294318.863761594574078983,
                    "percent": 2.43,
                    "price": 0.122863592856562970000000,
                    "tokenCreator": false,
                    "isLocked": 0
                },
                .....................
            ]
        }
    },
    "status": {
        "timestamp": "2025-03-17T11:00:53.285Z",
        "error_code": "0",
        "error_message": "SUCCESS",
        "elapsed": "0",
        "credit_count": 0
    }
}
```
## Top Traders          
**Source:** Derived from CMC inspection      
**Methor:** GET      
**API:** 
```
https://api.coinmarketcap.com/dexer/v3/dexer/top-trader?topRanked=false&platformId=14&sortBy=realizeProfit&sortDirection=DESC&period=7d&tokenAddress=0x5c85d6c6825ab4032337f11ee92a72df936b46f6&size=5&scope=token
```
**Response:**
```
{
    "data": [
        {
            "platformId": 14,
            "platformCryptoId": 1839,
            "traderAddress": "0xcb0150aad1043c16611daad32071e7062751f139",
            "tokenSymbol": "mubarak",
            "tokenName": "mubarak",
            "tokenAddress": "0x5c85d6c6825ab4032337f11ee92a72df936b46f6",
            "tokenCryptoId": "36041",
            "realizeProfit": 462258.2179102245,
            "unrealizeProfit": 985319.2306116563,
            "totalProfit": 1447577.448521881,
            "roi": 6.986911091050902782572161996103752,
            "totalTrades": 63,
            "totalBuy": 13,
            "totalSell": 50,
            "numDays": 7,
            "addressFormatUrl": "https://bscscan.com/address/%s",
            "createDate": "1742283177146",
            "tradeDate": "1742274000",
            "lastTradeDate": "1742198811"
        },
        ..........................
    ],
    "status": {
        "timestamp": "2025-03-18T09:12:34.641Z",
        "error_code": "0",
        "error_message": "SUCCESS",
        "elapsed": "0",
        "credit_count": 0
    }
}
```
## Community             
**Source:** Derived from CMC inspection      
**Method:** POST         
**API:** 
```
https://api.coinmarketcap.com/gravity/v3/gravity/condition/query
```
**Payload:**
```
"cryptoId": "36041",
"overView": false,
"type": "ALL"
```
**Response:**
```
{
    "data": {
        "tweetDTOList": [
            {
                "gravityId": "356333716",
                "owner": {
                    "nickname": "Fortune Crypto",
                    "handle": "FortuneNode",
                    "avatarId": "61b9aaf1e0de0c0544f5c449",
                    "createdTime": "1684145219716",
                    "oldUserId": "6462044370f5700e0311e45f",
                    "type": 2,
                    "status": 0,
                    "biography": "BEST AI TRADING AGENT  | GEM ALPHA SINCE 2019 | Top Binance Square Creator | 200K+ Community | DM for Collab 📩 | Join Telegram for Free AI Signals 🔗👇🏻",
                    "originalBiography": "[[{\"type\":\"text\",\"content\":\"BEST AI TRADING AGENT  | GEM ALPHA SINCE 2019 | Top Binance Square Creator | 200K+ Community | DM for Collab 📩 | Join Telegram for Free AI Signals 🔗👇🏻\"}]]",
                    "websiteLink": "https://beacons.ai/fortunecrypto",
                    "authType": 1,
                    "announceType": 0,
                    "lastUpdateNickname": 1733976538769,
                    "lastUpdateAvatarId": 1733893910959,
                    "avatar": {
                        "url": "https://s3.coinmarketcap.com/static-gravity/image/2db337d8481443f5aadb4c6afcdef165.jpg",
                        "status": 2
                    },
                    "websiteAuditId": "658bee60e8548e671643933c",
                    "websiteAuditStatus": 2,
                    "preWebsite": "",
                    "vip": false,
                    "banner": {
                        "url": "https://s3.coinmarketcap.com/static-gravity/image/ea2d9857c35d4e4aabf96dc61266eb14.png",
                        "status": 2,
                        "originalBannerUrl": "https://s3.coinmarketcap.com/static-gravity/image/372cbfd8e30a457497b72a7b9fdbf8e3.png"
                    },
                    "canPostLongPoll": false,
                    "frames": [
                        {
                            "id": "203",
                            "name": "Bitcoin ATH",
                            "url": "https://s3.coinmarketcap.com/static-gravity/image/b05918c90c6a4644b611a73f29f07d19.png",
                            "description": "Bitcoin All-Time High",
                            "select": true
                        }
                    ],
                    "badges": [],
                    "mediaLanguage": "en",
                    "guid": "93230579"
                },
                "rootId": "356333716",
                "textContent": "$MUBARAK Listed on #Bitget ✅\n\n\nTrade Now 🥳 : partner.bitgetapp.com/bg/Y01RAA",
                "photoIds": [
                    "https://s3.coinmarketcap.com/static-gravity/image/63e7a67bd0f0428481eec3f36d6440a7.jpg"
                ],
                "commentCount": "0",
                "likeCount": "1",
                "isLiked": false,
                "reactions": [
                    {
                        "gravityId": "356333716",
                        "type": 4,
                        "count": "0",
                        "reacted": false
                    },
                    .................
                ],
                "reactionsV2": [
                    {
                        "gravityId": "356333716",
                        "type": 4,
                        "count": "0",
                        "reacted": false
                    },
                    ...................
                ],
                "postTime": "1742288797523",
                "status": 0,
                "originalContent": "[[{\"content\":{\"id\":36041,\"symbol\":\"MUBARAK\",\"slug\":\"mubarak\",\"name\":\"Mubarak\"},\"type\":\"token\"},{\"type\":\"text\",\"content\":\" Listed on \"},{\"content\":{\"tag\":\"Bitget\"},\"type\":\"hashtag\"},{\"type\":\"text\",\"content\":\" ✅\"}],[{\"type\":\"text\",\"content\":\"\\n\"}],[{\"type\":\"text\",\"content\":\"Trade Now 🥳 : \"},{\"type\":\"link\",\"content\":{\"url\":\"partner.bitgetapp.com/bg/Y01RAA\"}}]]",
                "type": 0,
                "isYours": false,
                "topics": [
                    "Bitget"
                ],
                "oneLinerTopics": [],
                "currencies": [
                    {
                        "id": 36041,
                        "symbol": "MUBARAK",
                        "slug": "mubarak"
                    }
                ],
                "projectUser": false,
                "linkCardVisible": true,
                "repostCount": "0",
                "pinned": false,
                "languageCode": "en",
                "isVideo": false,
                "images": [
                    {
                        "type": 1,
                        "url": "https://s3.coinmarketcap.com/static-gravity/image/63e7a67bd0f0428481eec3f36d6440a7.jpg",
                        "width": 1080,
                        "height": 1080
                    }
                ],
                "hasVote": false,
                "sourceType": 1,
                "isLive": false,
                "isAnnouncement": false,
                "impressionCount": "11",
                "hasTreasureBoxToOpen": false,
                "linkHashes": [
                    "ed0bf26b4a92a945c4f2e073213d9537fb64e310"
                ],
                "links": [
                    "partner.bitgetapp.com/bg/Y01RAA"
                ]
            },
            ...........
        ],
        "allow": true,
        "lastScore": "1742281053643"
    },
    "status": {
        "timestamp": "2025-03-18T09:08:52.326Z",
        "error_code": "0",
        "error_message": "SUCCESS",
        "elapsed": "0",
        "credit_count": 0
    }
}
```
