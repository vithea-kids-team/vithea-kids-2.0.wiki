#Welcome to the vithea-kids-api wiki!


### All endpoints are prefixed by /vithea-kids-api

## Common endpoints

| METHOD        | ENDPOINT              | USAGE                  | RECEIVES              | RETURNS              |
| ------------- |:---------------------:| ----------------------:| ---------------------:| --------------------:|
| POST          | login                 | Authenticate users     | username, password    | authentication token |
| POST          | logout                | | | |

## Child application endpoints

| METHOD        | ENDPOINT              | USAGE                  | RECEIVES              | RETURNS              |
| ------------- |:---------------------:| ----------------------:| ---------------------:| --------------------:|
| GET           | greetingmessage       |                        |                       |                      |
| GET           | listsequences         |                        |                       |                      |

## Caregiver application endpoints

| METHOD        | ENDPOINT              | USAGE                  | RECEIVES              | RETURNS              |
| ------------- |:---------------------:| ----------------------:| ---------------------:| --------------------:|
| POST          | signup                | Register caregiver | | |