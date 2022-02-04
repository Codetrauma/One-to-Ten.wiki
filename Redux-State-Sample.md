```
{
    users: {
        byId: {
            1: {
                "id": 1,
                "first_name": "Demo",
                "last_name": "User",
                "email": "demo@demo.com",
                "gender": "Woman",
                "dob": "01/02/2000",
                "biography": "Just a demo user.",
                "facebook": "demouser",
                "twitter": "demousertweets",
                "instagram": "demouserig",
                "snapchat": "demousersnaps",
                "github": "demousercodes",
            },
            2: {
                "id": 2,
                "first_name": "Test",
                "last_name": "User",
                "email": "test@test.com",
                "gender": "Nonbinary",
                "dob": "01/01/2001",
                "biography": "Just a test user.",
                "facebook": "testuser",
                "twitter": "testusertweets",
                "instagram": "testuserig",
                "snapchat": "testusersnaps",
                "github": "testusercodes",
            },

        },
        allIds: [1, 2]
    },
    surveys: {
        byId: {
            1: {
                "name": "Family",
                "author_id": "1",
            },
            2: {
                "name": "Leisure",
                "author_id": "1",
            },
        },
        allIds: [1, 2]
    },
    surveyResponses: {
        byId: {
            1: {
                "user_id": 1,
                "survey_id": 1,
            },
            2: {
                "user_id": 2,
                "survey_id": 1,
            },
            2: {
                "user_id": 1,
                "survey_id": 2,
            },
        },
    },
    questions: {
        byId: {
            1: {
                "order": 1,
                "text": "",
                "one_label": "",
                "ten_label": "",
                "survey_id": 1,
            },
            2: {
                "order": 2,
                "text": 1,
                "one_label": "",
                "ten_label": "",
                "survey_id": 1,
            },
        },
        allIds: [1, 2]
    },
    questionStats: {
        byQuestionId: {
            1: {
                "response_count": 2,
                "average": 5,
                "question_id": 1,
            },
            2: {
                "response_count": 1,
                "average": 8,
                "question_id": 2,
            },
        },
        allByQuestionIds: [1]
    },
    questionResponses: {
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
}
```