# HomeAssistant

## Running Tests

- cd /usr/lib/python3-homeassistant/ptest/ && bash <(sed 's/--automake//g' run-ptest)
- cd /usr/lib/python3-homeassistant/ptest/ && bash <(sed 's/--automake//g' run-ptest) | grep '^FAILED'
- ptest-runner python3-homeassistant | grep '^FAIL:'

## Todo

- Add all integrations to homeassistant
- Adjust scripts etc now everything is in place
- Start repairing pytests of all other packages

## Missing components tests

- Need bluetooth support
  - ${PN}-bluetooth \
  - ${PN}-acaia \
  - ${PN}-ibeacon \
  - ${PN}-govee-ble \

- Unknown error
  - ${PN}-flume \
  - ${PN}-energyzero \
  - ${PN}-esphome \
  - ${PN}-atag \
  - ${PN}-ai-task \
  - ${PN}-go2rtc \
  - ${PN}-google \

- Wrong numpy version for dependency numba
  - ${PN}-gdacs \
  - ${PN}-geo-json-events \
  - ${PN}-geo-rss-events \
  - ${PN}-geonetnz-quakes \
  - ${PN}-geonetnz-volcano \

- Need Internet access
  - ${PN}-file-upload \
  - ${PN}-generic \
  - ${PN}-cloud \
  - ${PN}-camera \
  - ${PN}-google-drive \
  - ${PN}-google-generative-ai-conversation \
