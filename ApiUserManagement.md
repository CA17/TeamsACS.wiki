## Initialize the superuser

The superuser needs to be configured in a command line terminal, execute the following command on the TeamsACS server

    teamsacs --init-admin -admin=<username>

The above operation will create or update the administrator user, and print the administrator API Secret on the console after successful execution


## Create a normal API user

Request

    POST http://{{nbi_url}}/nbi/opr/add
    Content-Type: application/json
    authorization: Bearer {{nbi_token}}
    
    {
        "id": "5f9ec620-bad9-51d7-a062-e6ac-00f0fa6s",
        "email": "test@teamsacs.com",
        "username": "opr",
        "level": "opr",
        "remark": "opr"
    }

