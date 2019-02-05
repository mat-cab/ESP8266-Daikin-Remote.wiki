The custom variables are found in the `source/include/CustomConstants.h`.
This file must be customized before the binary is uploaded into the ESP8266.

Once the `CustomConstants.h` file is modified, you can continue with [[Uploading the binary to the ESP8266]].

# General information

## `TIMEZONE`
The timezone is necessary so that the internal time of the ESP8266 is properly set wrt the UTC time received while receiving the schedule.
The format is `<+/->HHMM`.
Note that the `+` is mandatory.
There is no DST setting available.

# WIFI information

## `WIFI_SSID`
This is the name of the Wifi network to connect to.

## `WIFI_PASSWD`
This is the password of the Wifi network to connect to.

# Thingspeak information
A Thingspeak channel is used to upload all measures made by the ESP8266.

## `IOT_CHANNEL_ID`
This information is available as the Channel ID on Thingspeak.

## `IOT_STREAM_KEY`
This information is available as the `WRITE_API_KEY` in the API Keys section of your Thingspeak channel.

# Schedule information

## `SCHEDULE_URL`
This is the gist url for your schedule. It is the adress of the raw file of your gist.
Note that the url part between raw and your filename is to be deleted (this is the revision of your file). This way, the schedule is updated automatically.
