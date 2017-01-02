## Paths: ##

For both backgrounds and icons, the path field refers to either an "asset" (an internal image) or a "file" (an uploaded/imported image).

##Events##
###Event schema:###
```
"command_type": <int. ??>,  
"server_name": <string.  Server name, default "-layout-default">,  
"event_string": <string.  Name of event to launch>,  
"payload": <string.  default "[]">,  
"is_durable": <boolean. ??>,  
"type": <int.  ??>
```

###Example Event:###

```
"command_type": 0,  
"server_name": "-layout-default",  
"event_string": "Ledstripwhite",  
"payload": "[]",  
"is_durable": false,  
"type": 0
```

###Example Event with payload:###

```
"command_type": 0,
"server_name": "-layout-default",
"event_string": "Volume",
"payload": "[\"${value}\"]",
"is_durable": false,
"type": 0
```

###Example Event Type 2:###

```
"widget_identifier": "volume",
"command_type": 0,
"prop": {
  "key": "value",
  "to": "${value}"
},
"permanent": true,
"type": 2,
"event_string": "${value}"
```

###Example Event Type 3:###

```
"type": 3,
"event_string": "Fernsehen",
"command_type": 1,
"show_layout_type": 0
```

###Example Event Type 4 (I believe that "type 4" events are "open applications" events):###

```
"command_type": 0,
"application": "com.katecca.screenofflock",
"type": 4
```