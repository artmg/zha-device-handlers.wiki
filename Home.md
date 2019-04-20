This zha-device-handlers wiki was created to coordinate the gathering of documentation for the ZHA component.
The important outputs from here will be transcribed to the [ZHA component page in the HA Docs](https://www.home-assistant.io/components/zha/ [source](https://github.com/home-assistant/home-assistant.io/blob/next/source/_components/zha.markdown)

## Sections

Introduction
Alternatives
Start using
How to get Support

## Concepts to explain

* Devices
* Endpoints
* Clusters
* Attributes


## Support Suggestions

Since v 0.8? the ZHA component has been extensively improved, 
and you might well consider [updating your HA version](/docs/installation/updating/)
There is now a Configuration Page especially for ZHA 
which makes it much simpler to add, remove and configure devices.

## Device Renaming

Historically there have been different possible ways to rename Devices provided by ZHA and the Entities behind them. 

1. the `homeassistant:  customize:` node via `customize.yaml`
2. User name in the ZHA configuration page
3. via the Entity Registry. 

### Entity Registry

In some older versions the only way to change name in the Entity Registry 
was via a _Settings_ cog icon in the top right corner of light devices and zha entities. 
In more recent versions there is an Entity Registry page in the Configuration section. 


## Overrides

You can override some aspects of configuration using the `zha device_config` node.
You may find it more convenient to move the actual changes into a separate file

configuration.yaml

```
zha:
  device_config: !include zha-device-overides.yaml
```

zha-device-overides.yaml

```
# called by  zha:  node   device_config:    
# so lines requires a double indent (4 spaces)
#
# entries should be address-endpoint
# to see a list use   bellows -d /dev/null devices -D /path/toYour/zigbee.db

    00:12:34:00:ab:12:ef:89-1:
      type: 'light'
```


## Threads to pull together:

* most standard ZHA profile zigbee devices and not much on the ZLL profile. We’re getting better with every release. We need to start a running list of known working devices... [HA isssue #22443](https://github.com/home-assistant/home-assistant/issues/22443)
* keep an ear to [the Discord HA zigbee channel](https://discordapp.com/channels/330944238910963714/551843655682490399)
* check [recent forum posts on ZHA](https://community.home-assistant.io/search?q=zha%20after%3A2019-04-01)
*  

