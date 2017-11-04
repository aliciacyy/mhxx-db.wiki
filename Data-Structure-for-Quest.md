    Quest {
      title: string, // This identifies the rank e.g. 3 for 3 stars
      listOfQuests: ListOfQuests[] // These are the list of quests categorized in 3 stars
    }

    ListOfQuests {
      rank: number,
      titleJa: string,
      titleEn: string,
      location: string,
      type: string,
      main: string,
      sub: string,
      rewardA: RewardItem[],
      rewardB: RewardItem[],
      subReward: RewardItem[]
    }

    RewardItem {
      nameJa: string,
      nameEn: string,
      chance: number
    }

Sample JSON:

    {
      "title": 1,
      "listOfQuests": [{
        "rank": 1,
        "titleJa": "轟竜ティガレックス",
        "titleEn": "Tigrex by the Tail",
        "location": "J. Frontier Night",
        "type": "Hunt",
        "main": "Hunt a Tigrex",
        "sub": "Deliver 1 Wyvern Tear",
        "rewardA": [
          {
            "nameJa": "轟竜の甲殻",
            "nameEn": "Tigrex Shell",
            "chance": 100
          },
          {
            "nameJa": "轟竜の鱗",
            "nameEn": "Tigrex Scale",
            "chance": 30
          }
        ],
        "rewardB": [
          {
            "nameJa": "轟竜の甲殻",
            "nameEn": "Tigrex Shell",
            "chance": 100
          }
        ],
        "subReward": [
          {
            "nameJa": "轟竜の甲殻",
            "nameEn": "Tigrex Shell",
            "chance": 100
          }
        ]
      }