## Latest token info   
**Method:** GET     
**API:**    
```
https://www.okx.com/priapi/v1/dx/market/v2/latest/info?tokenContractAddress=6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN&chainId=501&t=1738083484102
```
   
**Response:**
```
{
    "code": 0,
    "data": {
        "chainBWLogoUrl": "https://static.coinall.ltd/cdn/assets/imgs/227/2C597ACB210BFE51.png",
        "chainLogoUrl": "https://static.coinall.ltd/cdn/wallet/logo/SOL-20220525.png",
        "chainName": "Solana",
        "change": "10.13",
        "change1H": "0.63",
        "change4H": "2.18",
        "change5M": "-0.32",
        "circulatingSupply": "199999687.8607570000",
        "dappList": [],
        "holders": "710116",
        "isCollected": "",
        "isNotSupportTxNativeToken": "0",
        "isSubscribe": "0",
        "isSupportBlinksShareUrl": "1",
        "isSupportHolder": "1",
        "isSupportMarketCapKline": "1",
        "isTxPrice": "1",
        "liquidity": "696542989.074268811699538086144341908",
        "marketCap": "5957732171.342862617783488304",
        "maxPrice": "30.999329345115935",
        "minPrice": "23.827782845983318",
        "moduleType": "0",
        "price": "29.788707347837120601",
        "riskLevel": "2",
        "supportLimitOrder": "1",
        "supportMemeMode": "1",
        "supportSingleChainSwap": "1",
        "supportSwap": "1",
        "tagList": [
            [
                "communityRecognized"
            ],
            [
                "suspiciousHoldingRatio_0.01240000"
            ],
            [
                "devHoldingStatus_buy"
            ],
            [
                "devHoldingRatio_0.0140"
            ],
            [
                "snipersClear_1"
            ],
            [
                "snipersTotal_1"
            ]
        ],
        "tokenContractAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
        "tokenLogoUrl": "https://static.oklink.com/cdn/web3/currency/token/501-6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN-98.png/type=default_350_0?v=1737123939382",
        "tokenName": "OFFICIAL TRUMP",
        "tokenSymbol": "TRUMP",
        "top10HoldAmountPercentage": "92.5704081441328223",
        "tradeNum": "11176094.89578",
        "transactionNum": "256093",
        "volume": "318134400.567722574943871243",
        "wrapperTokenContractAddress": ""
    },
    "detailMsg": "",
    "error_code": "0",
    "error_message": "",
    "msg": ""
}
```

## Market overview and social links      
**Method:** GET       
**API:**
```
https://www.okx.com/priapi/v1/dx/market/v2/token/overview?chainId=501&tokenContractAddress=6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN&t=1738071005137
```
**Response:**
```
{
    "code": 0,
    "data": {
        "basicInfo": {
            "chainLogoUrl": "https://static.coinall.ltd/cdn/wallet/logo/SOL-20220525.png",
            "chainName": "Solana",
            "isMeme": "0",
            "isNativeToken": "false",
            "isNotSupportTxNativeToken": "0",
            "tokenContractAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN"
        },
        "learnMore": {
            "explorer": "",
            "officialWebSite": "https://gettrumpmemes.com/",
            "whitePaper": ""
        },
        "marketInfo": {
            "burntLiquidity": "",
            "circulatingSupply": "199999687.8607570000",
            "holders": "710089",
            "marketCap": "5960351578.644144650838566463",
            "maxSupply": "999999687.8607570000",
            "priceChange1H": "0.53",
            "priceChange24H": "10.86",
            "priceChange4H": "2.19",
            "priceChange5M": "0.19",
            "riskLevel": "2",
            "snipersClear": "1",
            "snipersTotal": "1",
            "suspiciousRatio": "0.0059",
            "totalLiquidity": "697077719.087637901535762695626332541"
        },
        "memeInfo": null,
        "socialMedia": {
            "description": "",
            "discord": "",
            "facebook": "",
            "github": "",
            "medium": "",
            "officialWebsite": "https://gettrumpmemes.com/",
            "reddit": "",
            "telegram": "",
            "twitter": "https://twitter.com/GetTrumpMemes"
        },
        "tagList": [
            [
                "communityRecognized"
            ],
            [
                "suspiciousHoldingRatio_0.01240000"
            ],
            [
                "devHoldingStatus_buy"
            ],
            [
                "devHoldingRatio_0.0140"
            ],
            [
                "snipersClear_1"
            ],
            [
                "snipersTotal_1"
            ]
        ],
        "tokenTagVO": {
            "snipersTotal": {
                "tagExt": null,
                "tagType": "DISCRETE_VALUE",
                "tagValue": "1"
            },
            "communityRecognized": {
                "tagExt": null,
                "tagType": "NO_VALUE",
                "tagValue": ""
            },
            "suspiciousHoldingRatio": {
                "tagExt": null,
                "tagType": "CONTINUOUS_VALUE",
                "tagValue": "0.01240000"
            },
            "devHoldingRatio": {
                "tagExt": null,
                "tagType": "CONTINUOUS_VALUE",
                "tagValue": "0.0140"
            },
            "snipersClear": {
                "tagExt": null,
                "tagType": "DISCRETE_VALUE",
                "tagValue": "1"
            },
            "devHoldingStatus": {
                "tagExt": null,
                "tagType": "DISCRETE_VALUE",
                "tagValue": "buy"
            }
        },
        "tokenThirdPartInfo": {
            "bubbleMapsUrl": "https://app.bubblemaps.io/sol/token/6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN"
        }
    },
    "detailMsg": "",
    "error_code": "0",
    "error_message": "",
    "msg": ""
}
```

## Analyse market risk     
**Method:** GET        
**API:**    
```
https://www.okx.com/priapi/v1/dx/market/v2/risk/new/check?chainId=501&tokenContractAddress=6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN&t=1738071005139
```
**Response:**   
```
{
    "code": 0,
    "data": {
        "buyTaxes": "",
        "contractAnalysis": {
            "highRiskList": [],
            "lowRiskList": [
                {
                    "newRiskDesc": "If this token is a soulbound token issued by the official program, it’ll be untransferrable.",
                    "newRiskLabel": "No",
                    "newRiskName": "Soulbound token (SBT)",
                    "riskDesc": "If this token is a soulbound token issued by the official program, it’ll be untransferrable.",
                    "riskName": "This isn’t a soulbound token (SBT)"
                },
                {
                    "newRiskDesc": "Tokens issued by official programs meet the SPL standard. Tokens that don’t meet this standard may contain undetectable functions.",
                    "newRiskLabel": "No",
                    "newRiskName": "Misses the SPL standard",
                    "riskDesc": "This token is issued by the official program. It meets the SPL standard.",
                    "riskName": "Meets the SPL standard"
                },
                {
                    "newRiskDesc": "If this token contract freezes its first-time holders, it’ll prevent these holders from trading this token for a period of time.",
                    "newRiskLabel": "No",
                    "newRiskName": "Freezes first-time holders",
                    "riskDesc": "If this token contract freezes its first-time holders, it’ll prevent these holders from trading this token for a period of time.",
                    "riskName": "Doesn’t freeze first-time holders"
                },
                {
                    "newRiskDesc": "If the contract owner can modify the transaction tax and raise it to over 50%, the token could be untradable as a result.",
                    "newRiskLabel": "No",
                    "newRiskName": "Can modify transaction tax",
                    "riskDesc": "If the contract owner can modify the transaction tax and raise it to over 50%, the token could be untradable as a result.",
                    "riskName": "Transaction tax can’t be modified"
                },
                {
                    "newRiskDesc": "If the contract contains proxy functions, the contract owner can replace the token’s logic with proxy contracts, affecting the token’s price and functions.",
                    "newRiskLabel": "No",
                    "newRiskName": "Has proxy functions",
                    "riskDesc": "If the contract contains proxy functions, the contract owner can replace the token’s logic with proxy contracts, affecting the token’s price and functions.",
                    "riskName": "No proxy function"
                },
                {
                    "newRiskDesc": "If there are unspecified additional issuance functions, they can lead to an increase in the token’s circulating supply, affecting its price.",
                    "newRiskLabel": "No",
                    "newRiskName": "Can issue additional tokens",
                    "riskDesc": "If there are unspecified additional issuance functions, they can lead to an increase in the token’s circulating supply, affecting its price.",
                    "riskName": "No additional issuance"
                },
                {
                    "newRiskDesc": "If there are such accounts, they can freeze the token holders and prevent them from trading this token.",
                    "newRiskLabel": "No",
                    "newRiskName": "Has accounts with freeze permissions",
                    "riskDesc": "If there are such accounts, they can freeze the token holders and prevent them from trading this token.",
                    "riskName": "No accounts with freeze permissions"
                },
                {
                    "newRiskDesc": "If privileged account authorization isn’t renounced in this token contract, the privileged accounts could alter the contract or implement other exploits, causing asset loss.",
                    "newRiskLabel": "No",
                    "newRiskName": "Authorization retained",
                    "riskDesc": "If privileged account authorization isn’t renounced in this token contract, the privileged accounts could alter the contract or implement other exploits, causing asset loss.",
                    "riskName": "Authorization renounced"
                },
                {
                    "newRiskDesc": "If there are privileged addresses in this token, they could alter the holder’s assets, such as burning or transferring the held tokens.",
                    "newRiskLabel": "No",
                    "newRiskName": "Has privileged addresses",
                    "riskDesc": "If there are privileged addresses in this token, they can alter the holder’s assets, such as burning or transferring the held tokens.",
                    "riskName": "No privileged addresses"
                },
                {
                    "newRiskDesc": "If the token’s full name, symbol, and other metadata are modifiable, the modified token information could mislead users.",
                    "newRiskLabel": "No",
                    "newRiskName": "Can modify metadata",
                    "riskDesc": "If the token’s full name, symbol, and other metadata are modifiable, the modified token information could mislead users.",
                    "riskName": "Metadata can’t be modified"
                },
                {
                    "newRiskDesc": "If this token has previously used its blocklist permissions to block certain addresses, the blocked addresses would no longer be able to trade this token.",
                    "newRiskLabel": "No",
                    "newRiskName": "Used blocklist functions",
                    "riskDesc": "This token has never used any blocklist permissions to block any address.",
                    "riskName": "No blocklist used"
                }
            ],
            "middleRiskList": []
        },
        "extraAnalysis": {
            "highRiskList": [],
            "lowRiskList": [],
            "middleRiskList": []
        },
        "highRiskNum": "0",
        "lowRiskNum": "13",
        "middleRiskNum": "0",
        "riskLevel": "2",
        "sellTaxes": "",
        "swapAnalysis": {
            "highRiskList": [],
            "lowRiskList": [
                {
                    "newRiskDesc": "If a token contains malicious code, it’s a honeypot token and can’t be traded.",
                    "newRiskLabel": "No",
                    "newRiskName": "Honeypot",
                    "riskDesc": "No malicious code is found in this token at the moment.",
                    "riskName": "Unlikely to be a honeypot token"
                },
                {
                    "newRiskDesc": "If there are fee-stealing functions, they can steal fees during approvals or transfers, causing unsuccessful transactions or asset loss.",
                    "newRiskLabel": "No",
                    "newRiskName": "Can steal fees",
                    "riskDesc": "If there are fee-stealing functions, they can steal fees during approvals or transfers, causing unsuccessful transactions or asset loss.",
                    "riskName": "No fee-stealing functions"
                }
            ],
            "middleRiskList": []
        }
    },
    "detailMsg": "",
    "error_code": "0",
    "error_message": "",
    "msg": ""
}
``` 

## Token trading history info        
**Note:** The type will be changed to retrieve trading history for intervals.    
* type= 4 for interval 5m
* type= 1 for interval 1h
* type= 2 for interval 4h
* type= 3 for interval 24h

**Method:** GET    
**API:**    
```
https://www.okx.com/priapi/v1/dx/market/v2/trading-history/info?type=1&chainId=501&tokenContractAddress=6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN&t=1738084910375
```
**Response:**
```
{
    "code": 0,
    "data": {
        "buyAmountUsd": "3704458.55045809929",
        "buyNo": "4039",
        "buyTraders": "810",
        "hasPushed": true,
        "sellAmountUsd": "3793638.04120596899",
        "sellNo": "4066",
        "sellTraders": "1249",
        "totalAmountUsd": "7498096.59166406828",
        "totalNo": "8105",
        "totalTraders": "1615"
    },
    "detailMsg": "",
    "error_code": "0",
    "error_message": "",
    "msg": ""
}
```
## Token trading history       
**Method:** POST    
**API:**  
```
https://www.okx.com/priapi/v1/dx/market/v2/trading-history/filter-list?t=1738082993137
```
**Payload:** 
```
{
    "desc":true,  // optional
    "limit":100,  // optional, max limit 1000
    "orderBy":"timestamp",  // optional
    "tradingHistoryFilter":{
        "chainId":501, // required
        "tokenContractAddress":"6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN", // required
        "type":"0",  // optional
        "userAddressList":[],  // optional
        "volumeMax":"",  // optional
        "volumeMin":""  // optional
    }
}
```
**Response:** 
```
{
    "code": 0,
    "data": {
        "hasMore": "1",
        "list": [
            {
                "chainId": "501",
                "changedTokenInfo": [
                    {
                        "amount": "0.191946",
                        "tokenAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                        "tokenSymbol": "TRUMP"
                    },
                    {
                        "amount": "0.023933162",
                        "tokenAddress": "So11111111111111111111111111111111111111112",
                        "tokenSymbol": "SOL"
                    }
                ],
                "dexName": "Meteora DLMM",
                "id": "1738083100000!@#34!@#13624478648",
                "isBuy": "0",
                "poolLogoUrl": "https://static.coinall.ltd/cdn/web3/protocol/logo/1710498417995.png/type=png_350_0",
                "price": "29.21165949464954",
                "tagList": [],
                "timestamp": 1738083100000,
                "tokenTagVO": null,
                "txHashUrl": "https://solscan.io/tx/4VnNpGPDXQn9MiKnr15QYcBPmvaQD6xSJr3CqifkXB1aT2NuordG8DRYhRByMkGHVnU61fuuYu8uakek3s7pPmrW",
                "userAddress": "Cdx4Yt2TED94J9fPbDqmJCwvmguzekkFhq35AauCpT4R",
                "userAddressTagVO": {},
                "volume": "5.607061193360000605"
            },
            {
                "chainId": "501",
                "changedTokenInfo": [
                    {
                        "amount": "0.686389",
                        "tokenAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                        "tokenSymbol": "TRUMP"
                    },
                    {
                        "amount": "20.065563",
                        "tokenAddress": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
                        "tokenSymbol": "USDC"
                    }
                ],
                "dexName": "Solfi",
                "id": "1738083098000!@#75!@#13624477019",
                "isBuy": "1",
                "poolLogoUrl": "https://static.coinall.ltd/cdn/web3/protocol/logo/1736332229588.png/type=png_350_0",
                "price": "29.230591463004213",
                "tagList": [],
                "timestamp": 1738083098000,
                "tokenTagVO": null,
                "txHashUrl": "https://solscan.io/tx/63d24TSbmNBCYmEzEca2Dy3Xw2FhMTbE4akAYa1p9j7w4FmScY5ETDXhdEqd4jZ3enm1QEfiTe592cNJftyaoYWV",
                "userAddress": "DUdHbBhqQscFvEZp2PomofzmUF6ykgiC8yz6rq37QAcW",
                "userAddressTagVO": {},
                "volume": "20.063556443699998757"
            },
            {
                "chainId": "501",
                "changedTokenInfo": [
                    {
                        "amount": "1.453285",
                        "tokenAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                        "tokenSymbol": "TRUMP"
                    },
                    {
                        "amount": "42.483932",
                        "tokenAddress": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
                        "tokenSymbol": "USDC"
                    }
                ],
                "dexName": "Solfi",
                "id": "1738083097000!@#123!@#13624478695",
                "isBuy": "1",
                "poolLogoUrl": "https://static.coinall.ltd/cdn/web3/protocol/logo/1736332229588.png/type=png_350_0",
                "price": "29.230112198777253",
                "tagList": [],
                "timestamp": 1738083097000,
                "tokenTagVO": null,
                "txHashUrl": "https://solscan.io/tx/38tN3EaC7oDaajKv4zuwj6qaNx8DMc2P47wjTwVErEr6RswKJhGGXemfG72WmmDzYMcFE7nmUpoECgS1hezCCYZY",
                "userAddress": "HRE4QvPdrZCeYBKYVcUVfJBEbvefETRhmoWWHET7Nrjd",
                "userAddressTagVO": {},
                "volume": "42.479683606800000126"
            },
           ................................
       ]
    }
}
```
     
## Token holders     
**Method:** GET    
**API:**     
```
https://www.okx.com/priapi/v1/dx/market/v2/holders/tag/filter?chainId=501&tokenAddress=6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN&t=1738068676349
```
**Response:**
```
{
    "code": 0,
    "data": [
        {
            "buyCount": "0",
            "buyValue": "0",
            "chainId": "501",
            "explorerUrl": "https://solscan.io/account/2RH6rUTPBJ9rUDPpuV9b8z1YL56k1tYU6Uk5ZoaEFFSK",
            "extraOne": "0",
            "fundingSourceAddress": "DKbF4tuq3AiLAUYXNHfAxxxKiazZ8bpK5ap6chW8dfod",
            "fundingSourceAddressShowName": "",
            "fundingSourceTime": "1737126307000",
            "holdAmount": "800000003.89",
            "holdAmount1HChange": "0.2",
            "holdAmount24HChange": "0.2",
            "holdAmount4HChange": "0.2",
            "holdAmountPercentage": "80.000025359693915600",
            "holdCreateTime": "1737126307000",
            "holdVolume": "23621205070.0543582866417616961",
            "holderTagVO": null,
            "holderWalletAddress": "2RH6rUTPBJ9rUDPpuV9b8z1YL56k1tYU6Uk5ZoaEFFSK",
            "holdingTime": "0",
            "lastTradeTime": "",
            "maxHoldAmount": "800000003.89",
            "sellCount": "0",
            "sellValue": "0",
            "tagList": [
                [
                    "whales"
                ],
                [
                    "topHolder"
                ]
            ],
            "tokenContractAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
            "userAddressTagVO": {
                "topHolder": {
                    "tagExt": null,
                    "tagType": "NO_VALUE",
                    "tagValue": ""
                },
                "whales": {
                    "tagExt": null,
                    "tagType": "NO_VALUE",
                    "tagValue": ""
                }
            }
        },
        ....................
      ]
    }
```
## Token holders ranking list       
**Method:** GET    
**API:** 
```
https://www.okx.com/priapi/v1/dx/market/v2/holders/ranking-list?chainId=501&tokenAddress=6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN&t=1738081185227
```
**Response:**
```
{
    "code": 0,
    "data": {
        "holderRankingList": [
            {
                "buyCount": "0",
                "buyValue": "0",
                "chainId": "501",
                "explorerUrl": "https://solscan.io/account/2RH6rUTPBJ9rUDPpuV9b8z1YL56k1tYU6Uk5ZoaEFFSK",
                "extraOne": "0",
                "fundingSourceAddress": "DKbF4tuq3AiLAUYXNHfAxxxKiazZ8bpK5ap6chW8dfod",
                "fundingSourceAddressShowName": "",
                "fundingSourceTime": "1737126307000",
                "holdAmount": "800000003.89",
                "holdAmount1HChange": "",
                "holdAmount24HChange": "0.2",
                "holdAmount4HChange": "0.2",
                "holdAmountPercentage": "80.000025402418902500",
                "holdCreateTime": "1737126307000",
                "holdVolume": "23475894878.21113566463979223302",
                "holderTagVO": null,
                "holderWalletAddress": "2RH6rUTPBJ9rUDPpuV9b8z1YL56k1tYU6Uk5ZoaEFFSK",
                "holdingTime": "0",
                "lastTradeTime": "",
                "maxHoldAmount": "800000003.89",
                "sellCount": "0",
                "sellValue": "0",
                "tagList": [
                    [
                        "whales"
                    ],
                    [
                        "topHolder"
                    ]
                ],
                "tokenContractAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                "userAddressTagVO": {
                    "topHolder": {
                        "tagExt": null,
                        "tagType": "NO_VALUE",
                        "tagValue": ""
                    },
                    "whales": {
                        "tagExt": null,
                        "tagType": "NO_VALUE",
                        "tagValue": ""
                    }
                }
            },
           ......................
       ]
   }
```
## Hourly token holding amount (1-Day)  
**Method:** GET    
API:    
```
https://www.okx.com/priapi/v1/dx/market/v2/holders/over-time?chainId=8453&tokenAddress=0x0c1dc73159e30c4b06170f2593d3118968a0dca5
```
**Response:**
```
{
    "code": 0,
    "data": [
        {
            "holdersAmount": "107999",
            "holdingTime": "1737993600000"
        },
        {
            "holdersAmount": "107881",
            "holdingTime": "1737997200000"
        },
        {
            "holdersAmount": "107835",
            "holdingTime": "1738000800000"
        },
        {
            "holdersAmount": "107829",
            "holdingTime": "1738004400000"
        },
        {
            "holdersAmount": "107830",
            "holdingTime": "1738008000000"
        },
        {
            "holdersAmount": "107830",
            "holdingTime": "1738011600000"
        },
        {
            "holdersAmount": "107834",
            "holdingTime": "1738015200000"
        },
        {
            "holdersAmount": "107896",
            "holdingTime": "1738018800000"
        },
        {
            "holdersAmount": "107963",
            "holdingTime": "1738022400000"
        },
        {
            "holdersAmount": "108011",
            "holdingTime": "1738026000000"
        },
        {
            "holdersAmount": "108031",
            "holdingTime": "1738029600000"
        },
        {
            "holdersAmount": "108098",
            "holdingTime": "1738033200000"
        },
        {
            "holdersAmount": "108217",
            "holdingTime": "1738036800000"
        },
        {
            "holdersAmount": "108399",
            "holdingTime": "1738040400000"
        },
        {
            "holdersAmount": "108464",
            "holdingTime": "1738044000000"
        },
        {
            "holdersAmount": "108409",
            "holdingTime": "1738047600000"
        },
        {
            "holdersAmount": "108401",
            "holdingTime": "1738051200000"
        },
        {
            "holdersAmount": "108374",
            "holdingTime": "1738054800000"
        },
        {
            "holdersAmount": "108251",
            "holdingTime": "1738058400000"
        },
        {
            "holdersAmount": "108227",
            "holdingTime": "1738062000000"
        },
        {
            "holdersAmount": "108388",
            "holdingTime": "1738065600000"
        },
        {
            "holdersAmount": "108493",
            "holdingTime": "1738069200000"
        },
        {
            "holdersAmount": "108343",
            "holdingTime": "1738072800000"
        },
        {
            "holdersAmount": "108350",
            "holdingTime": "1738076400000"
        }
    ],
    "detailMsg": "",
    "error_code": "0",
    "error_message": "",
    "msg": ""
}
```

**Pool liquidity change history**   
**Method:** POST    
**API:**
```
https://www.okx.com/priapi/v1/dx/market/v2/pool-liquidity/change-history/filter-list?t=1738081973781
```
**Payload:**   
```
{
    "desc":true,  // optional
    "limit":100,  // optional, max limit 1000
    "orderBy":"timestamp",  // optional
    "poolHistoryFilter":{
        "chainId":501, // required
        "tokenContractAddress":"6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN", // required
        "type":"0",  // optional
        "userAddressList":[],  // optional
        "volumeMax":"",  // optional
        "volumeMin":""  // optional
    }
}
```
**Response:**
```
{
    "code": 0,
    "data": {
        "changeVOList": [
            {
                "chainId": "501",
                "changedTokenInfo": [
                    {
                        "amount": "0.275028",
                        "tokenSymbol": "TRUMP"
                    }
                ],
                "id": "1738082220000!@#85!@#180834701",
                "poolLogoUrl": "https://static.coinall.ltd/cdn/web3/protocol/logo/1710498417995.png/type=png_350_0",
                "poolName": "Meteora DLMM",
                "tagList": [],
                "timestamp": "1738082220000",
                "tokenContractAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                "tokenTagVO": null,
                "txHashUrl": "https://solscan.io/tx/4uEJkpWR9x7XaknxtNJ7PQEoJV4vL1ohMriXAVekB1BZPwqwqPU963XDCLR98MYgAmg1vmGXgn56rnwr9Nu8LiX",
                "type": "1",
                "userAddressTagVO": {},
                "userWalletAddress": "CnF8yaRcn2RMYupWJtKue5medfrTgBJaDgiD93QXbydd",
                "value": "7.974064128125539"
            },
            {
                "chainId": "501",
                "changedTokenInfo": [
                    {
                        "amount": "100.925012",
                        "tokenSymbol": "MELANIA"
                    }
                ],
                "id": "1738082190000!@#69!@#180834570",
                "poolLogoUrl": "https://static.coinall.ltd/cdn/web3/protocol/logo/1710498417995.png/type=png_350_0",
                "poolName": "Meteora DLMM",
                "tagList": [],
                "timestamp": "1738082190000",
                "tokenContractAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                "tokenTagVO": null,
                "txHashUrl": "https://solscan.io/tx/ULRAKsBNRuTnpFk76zQqW7D7VJD1nqkqJcqTJSgT2QDXZma8ZuSrkWDsVVpk4W6SjUqkEzM3tgRWaAAnaHT9UjU",
                "type": "1",
                "userAddressTagVO": {},
                "userWalletAddress": "DQY2aqfzaqvy85L1P3pqYdZHidnEJPSsoH8qmpQ5HKE6",
                "value": "243.99893088862328"
            },
            {
                "chainId": "501",
                "changedTokenInfo": [
                    {
                        "amount": "100.925012",
                        "tokenSymbol": "MELANIA"
                    },
                    {
                        "amount": "0.004998",
                        "tokenSymbol": "TRUMP"
                    }
                ],
                "id": "1738082137000!@#270!@#180834271",
                "poolLogoUrl": "https://static.coinall.ltd/cdn/web3/protocol/logo/1710498417995.png/type=png_350_0",
                "poolName": "Meteora DLMM",
                "tagList": [],
                "timestamp": "1738082137000",
                "tokenContractAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                "tokenTagVO": null,
                "txHashUrl": "https://solscan.io/tx/3jEwu6c86gJHKRUq32iFh8JbVHobbfpXqcWVe7uuBV94C5yQKjJHXcfcLvGMRhPoC22GrvrMBXb9XHSHB257v9eW",
                "type": "2",
                "userAddressTagVO": {},
                "userWalletAddress": "DQY2aqfzaqvy85L1P3pqYdZHidnEJPSsoH8qmpQ5HKE6",
                "value": "244.14384112508055505"
            },
            {
                "chainId": "501",
                "changedTokenInfo": [
                    {
                        "amount": "7.495711",
                        "tokenSymbol": "TRUMP"
                    },
                    {
                        "amount": "1.077245595",
                        "tokenSymbol": "SOL"
                    }
                ],
                "id": "1738082054000!@#168!@#180833846",
                "poolLogoUrl": "https://static.coinall.ltd/cdn/web3/protocol/logo/1710498417995.png/type=png_350_0",
                "poolName": "Meteora DLMM",
                "tagList": [],
                "timestamp": "1738082054000",
                "tokenContractAddress": "6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN",
                "tokenTagVO": null,
                "txHashUrl": "https://solscan.io/tx/5SukQgmvWd2fEMyHykRKENdBtW3N1C5H37HRmvyH1pFyR7AFfiqro4i8mpuVG3LtwHZcS6i8NABA4GyvnnGQnLWq",
                "type": "2",
                "userAddressTagVO": {},
                "userWalletAddress": "B3gvmUUUcSLXqFnaczMhx8ZuAuDasqAH8JtUdZfDwddD",
                "value": "469.94464442797536"
            },
            .......................
      ]
   }
}
``` 
## Graph data   
**Note:** We can fetch graph data for different intervals by changing the **bar** in the payload.     
* bar= (3,5,15,30)m for interval minutes
* bar= 1,2,4,6,12)H for interval hours
* bar= (1,2,3,5)D for interval days
* bar= 1W for interval week
* bar= (1,3)M for interval months

**Method:** Get    
**API:**   
```
https://www.okx.com/priapi/v5/dex/token/market/dex-token-hlc-candles?chainId=501&address=6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN&after=1738085568000&bar=1H&limit=118&t=1738085508829
```
**Response:**   
```
{
    "code": "0",
    "msg": "",
    "data": [
        [
            "1738083600000",
            "29.25275239264606035",
            "29.773485080575575247",
            "26.598743325734917501",
            "29.604168389709334585",
            "141369.210828",
            "4168153.9734083354899999",
            "0"
        ],
        [
            "1738080000000",
            "29.890740249343806908",
            "30.307323047427475067",
            "26.466862373262869446",
            "29.25275239264606035",
            "433791.966748",
            "12714633.8035163717400004",
            "1"
        ],
        [
            "1738076400000",
            "29.170862331414784346",
            "30.172536671016833873",
            "26.811980751588478915",
            "29.890740249343806908",
            "557868.791777",
            "16614834.0533489586899752",
            "1"
        ],
         ....................
    ]
}
```