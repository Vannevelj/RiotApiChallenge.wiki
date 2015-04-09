Welcome to the RiotApiChallenge wiki!

# Authorization

## Registration

### Internal

Endpoint: http://guesstheurf.azurewebsites.net/api/account/register
Data:

	public class UserModel
	{
		public string Username { get; set; }	
		public string Password { get; set; }
		public string ConfirmPassword { get; set; }
	}

### External

Endpoint: http://guesstheurf.azurewebsites.net/api/account/registerexternal
Data:

    string username
    string provider
    string externalaccesstoken

## Login

### Internal

Endpoint: http://guesstheurf.azurewebsites.net/token
Data:

    string username
    string password
    string grant_type (value: "password")
    string client_id (value: "default_web")