```
{
    user: {
        byId: {
            1: {
                "id": 1,
                "first_name": "Demo",
                "last_name": "User",
                "gender": "Woman",
                "biography": "Just a demo user.",
                "facebook": "demouser",
                "twitter": "demousertweets",
                "instagram": "demouserig",
                "snapchat": "demousersnaps",
                "tiktok": "demousertoks",
                "github": "demousercodes",
            },
            2: {
                "id": 2,
                "first_name": "Test",
                "last_name": "User",
                "gender": "Nonbinary",
                "biography": "Just a test user.",
                "facebook": "testuser",
                "twitter": "testusertweets",
                "instagram": "testuserig",
                "snapchat": "testusersnaps",
                "tiktok": "testusertoks",
                "github": "testusercodes",
            },
        },
    },
    surveys: {
        1: {
            "id": "1",
            "name": "Family",
        },
        2: {
            "id": "2",
            "name": "Leisure",
        },
    },
    surveyResponses: {
        bySurveyId: {
            1: {
                "id": 1,
                "user_id": 1,
                "survey_id": 1,
            },
            2: {
                "id": 2,
                "user_id": 1,
                "survey_id": 2,
            },
            5: {
                "id": 8,
                "user_id": 1,
                "survey_id": 5,
            },
        },
    },
    questions**: {
        byId: {
            1: {
                "id": 1,
                "text": "How do you feel about pineapples on pizza?",
                "one_label": "Hate it",
                "ten_label": "Love it",
                "survey_id": 5,
                "weight": 1,
            },
            2: {
                "id": 2,
                "text": "I would go over to a stranger's house on a first date",
                "one_label": "NO",
                "ten_label": "YES",
                "survey_id": 3,
                "weight": 1,
            },
        },
    },
    questionResponses***: {
        byId: {
            1: {
                "response": 1,
                "user_id": 1,
                "question_id": 2,
            },
            2: {
                "response": 10,
                "user_id": 2,
                "question_id": 2,
            },
            3: {
                "response": 8,
                "user_id": 1,
                "question_id": 2,
            },
        },
        allIds: [1, 2, 3]
    }
    matches: {
        byUserId: {
            2: {
                "id": 5,
                "compatibility_score": "5.0",
                "user_1_id": 1,
                "user_2_id": 2,
            },
            3: {
                "id": 2,
                "compatibility_score": "2.3",
                "user_1_id": 1,
                "user_2_id": 3,
            },
        },
        allMatches: [3, 2],
    },
    
}
```