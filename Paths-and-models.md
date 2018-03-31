Objects are located in database by paths. Let's imagine we want to generate or work with this database model:
```json
{
    "chats": {
        "chatA": {
            "title": "My chat",
            "members": {
                "774562384": {
                    "rol": "admin"
                },
                "775635684": {
                    "rol": "basic"
                }
            },
            "messages": {
                "djwersdveg": {
                    "message": "Hi John!",
                    "author": "775635684"
                },
                "djhsfdgssg": {
                    "message": "Hi!",
                    "author": "774562384"
                }
            }
        }
    },
    "users": {
        "774562384": {
            "name": "John",
            "birth": 1993
        },
        "775635684": {
            "name": "Mark",
            "birth": 1993
        }
    }
}
```