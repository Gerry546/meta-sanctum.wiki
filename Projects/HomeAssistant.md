# HomeAssistant

## Running Tests

- cd /usr/lib/python3-homeassistant/ptest/ && bash <(sed 's/--automake//g' run-ptest)
- ptest-runner python3-homeassistant | grep '^FAIL:'

## Todo

- Add all integrations to homeassistant
- Adjust scripts etc now everything is in place
- Start repairing pytests of all other packages

## Missing components tests
    ${PN}-acaia \
    ${PN}-ai-task \
    ${PN}-atag \
    ${PN}-bluetooth \
    ${PN}-camera \
    ${PN}-cloud \
    ${PN}-energyzero \
    ${PN}-esphome \
    ${PN}-flume \
    ${PN}-file-upload \