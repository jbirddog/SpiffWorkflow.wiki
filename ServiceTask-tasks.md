1. Staging needs an ssl cert so the Xero oauth callback url will be accepted
1. Go [here](https://developer.xero.com/app/manage/app/ebbe2aad-ca6a-438e-8e6e-a82a31e6eaf8/configuration) and add the staging https url. It should look like the localhost:7004 entry
1. Deploy [connector-proxy-status-im](https://github.com/sartography/connector-proxy-status-im/) to staging. It has all the oauth handling. I needed a `SECRET_KEY` env var added for the session library. Not sure if what is in `./bin/deploy` will work or not. Locally for me it is in a `config.py` that is .gitignore'd.
1. My [fork of the xero-python starter app](https://github.com/jbirddog/xero-python-oauth2-starter/tree/cmd) has example code for how the oauth flow is done via the connector proxy. Note my changes are in the `cmd` branch, not main.
1. Some UI is needed to allow adding secrets. There is an api similar to that used to populate the connector dropdown - but for auth flows @ http://{CONNECTOR_PROXY_URL}/v1/auths
