### 로그인 요청

`POST ip/login?code={asdf3421}`

##### req
query params

`code`

##### res
200 ok
```json
{
    name: 
    email:
    userId:
    token:
}
```

400 bad request
```json
{
    "timestamp": "2021-05-12T08:17:36.148+00:00",
    "status": 400,
    "error": "Bad Request",
    "message": "OAuth 인증에 실패 했습니다.",
    "path": "/login"
}
```


---



### get 로그아웃

`ip/logout`

#### req

header

`Authorization: Bearer {token}`

#### res

200ok



---



### get 선수목록

`ip/members/{teamName}`

#### res

```json
[
    {
        id: 1,
        name: 김광진,
        AVG: 0.32
    },
    {
        id: 2,
	name: 류현진,
	AVG: 0.33
    }
]
```



---



### get 게임목록

`ip/games`

#### req

header
`Authorization: Bearer {token}`

#### res

```json
[
    {
	homeTeamName: marvel,
	awayTeamName: tigers
    },
    {
	homeTeamName: tigers,
	awayTeamName: twins
    }
]
```



---



### get 게임 시작

`ip/games/{teamName}`

#### req

header
`Authorization: Bearer {token}`

#### res

```json
{
    playTeam: captin,
    roundInfo: {
        round: 2,
	strike: 1,
	ball: 2,
	out: 1,
	firstBase: true,
	secondBase: false,
	thirdBase: true
    },
    후공homeTeam: {
	teamName: captin,
	score: 1
	pitcher: {
	    name: 최동원,
	    pit: 39
	},
	hitter: {
	    name: 류현진,
	    AVG: 0.312,
	    TPA: 2,
	    hits(안타): 1
	},
	isOffense: true
    },
    선공awayTeam: {	},
    story: [볼(오래됨), 스트라이크]
}



{
    playTeam: captin,
    roundInfo: {
        round: 2,
	strike: 1,
	ball: 2,
	out: 1,
	firstBase: true,
	secondBase: false,
	thirdBase: true
    },
    offenceTeam: {
	teamName: captin,
	score: 1
	hitter: {
	    name: 류현진,
	    AVG: 0.312,
	    TPA: 2,
	    hits(안타): 1
	}
    },
    defenseTeam: {
        teamName: Marvel,
	score: 5
	pitcher: {
	    name: 최동원,
	    pit: 39
	}
    },
    story: [볼(오래됨), 스트라이크]
}
```

### error

#### 경기 중 406



---



### patch 게임 진행

`ip/games`

#### req

header
`Authorization: Bearer {token}`

**위에 res 그대로**

#### res

200코드나 에러



----



#### get 스코어

`ip/games/scores`

#### req

header
`Authorization: Bearer {token}`

#### res

```json
{
    homeTeam: {
	teamName: marvel,
	scores: [1, 0, 0, 0]
    },
    awayTeam: {
	teamName: captin,
	scores: [1, 2, 2]
    },
}
```



---



### get 멤버 별 스코어

`ip/games/scores/{teamName}`

#### req

header
`Authorization: Bearer {token}`

#### res

```json
[
    {
	id: 1,
	name: 김광진,
	TPA(타석): 1,
	hits: 1,
	out: 0
    },
    {
	id: 2,
	name: 류현진,
	TPA(타석): 1,
	hits: 0,
	out: 1
    }
]
```


