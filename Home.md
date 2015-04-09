Welcome to the RiotApiChallenge wiki!

# Authorization

## Registration

### Internal

**Endpoint**: http://guesstheurf.azurewebsites.net/api/account/register

**Data**:

    string username
    string password
    string confirmpassword

### External

**Endpoint**: http://guesstheurf.azurewebsites.net/api/account/registerexternal

**Data**:

    string username
    string provider
    string externalaccesstoken

## Login

### Internal

**Endpoint**: http://guesstheurf.azurewebsites.net/token

**Data**:

    string username
    string password
    string grant_type (value: "password")
    string client_id (value: "default_web")