# Members
サーバーに居るユーザーの情報を細かく表示します。
データはJSONで返ってきます。

使い方: `https://blade-next-zflbwahjyq.now.sh/api/guilds/:GuildID:/members/:UserID:`  
例: `http://blade-next-zflbwahjyq.now.sh/api/guilds/391390986770710528/members/351992405831974915` 

返り
```json
{
    "guildID": "391390986770710528",
    "userID": "351992405831974915",
    "joinedTimestamp": 1513385283056,
    "lastMessageChannelID": "391410659616620545",
    "deleted": false,
    "nickname": "InkoHX",
    "displayName": "InkoHX",
    "roles": [
        "399826525094019072",
        "452750625818673152",
        "391400238583382036",
        "454883703865344010",
        "399828098620850177",
        "400593166530641922",
        "399827109700435968",
        "399827296501891102",
        "391399409230807041",
        "391390986770710528"
    ]
}
```
