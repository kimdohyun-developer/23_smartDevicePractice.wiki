![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/3d9fd476-6162-4be1-9f73-7db9353243df)

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/d4a8a473-90d8-4f84-ad12-3f6e4afb1275)

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/3bbf5fd4-fd68-4755-949f-8c43fe682c81)

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/4cd5a250-0862-4592-81e7-8deff9cdc9dd)


# node-json

[
    {
        "id": "391be1288515e551",
        "type": "tab",
        "label": "플로우 3",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "74c9e1e602f74d08",
        "type": "mqtt in",
        "z": "391be1288515e551",
        "name": "",
        "topic": "sm/temp",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b34ec42244c07752",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 120,
        "y": 260,
        "wires": [
            [
                "777e6d74ea4121b3",
                "b333965f1dad09bc"
            ]
        ]
    },
    {
        "id": "777e6d74ea4121b3",
        "type": "debug",
        "z": "391be1288515e551",
        "name": "debug 1",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "statusVal": "",
        "statusType": "auto",
        "x": 320,
        "y": 260,
        "wires": []
    },
    {
        "id": "c0532ef1247ef779",
        "type": "mqtt in",
        "z": "391be1288515e551",
        "name": "",
        "topic": "sm/humid",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b34ec42244c07752",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 120,
        "y": 400,
        "wires": [
            [
                "6171886fee68b9f8",
                "5dd2db74447d777c"
            ]
        ]
    },
    {
        "id": "6171886fee68b9f8",
        "type": "debug",
        "z": "391be1288515e551",
        "name": "debug 2",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "false",
        "statusVal": "",
        "statusType": "auto",
        "x": 320,
        "y": 400,
        "wires": []
    },
    {
        "id": "5dd2db74447d777c",
        "type": "ui_gauge",
        "z": "391be1288515e551",
        "name": "",
        "group": "2b7ac01b.fc984",
        "order": 1,
        "width": 0,
        "height": 0,
        "gtype": "gage",
        "title": "humid",
        "label": "units",
        "format": "{{value}}",
        "min": 0,
        "max": 10,
        "colors": [
            "#00b500",
            "#e6e600",
            "#ca3838"
        ],
        "seg1": "",
        "seg2": "",
        "diff": false,
        "className": "",
        "x": 310,
        "y": 320,
        "wires": []
    },
    {
        "id": "b333965f1dad09bc",
        "type": "ui_gauge",
        "z": "391be1288515e551",
        "name": "",
        "group": "2b7ac01b.fc984",
        "order": 0,
        "width": 0,
        "height": 0,
        "gtype": "gage",
        "title": "Temperature",
        "label": "units",
        "format": "{{value}}",
        "min": 0,
        "max": 10,
        "colors": [
            "#00b500",
            "#e6e600",
            "#ca3838"
        ],
        "seg1": "",
        "seg2": "",
        "diff": false,
        "className": "",
        "x": 330,
        "y": 180,
        "wires": []
    },
    {
        "id": "b34ec42244c07752",
        "type": "mqtt-broker",
        "name": "",
        "broker": "broker.hivemq.com",
        "port": "1883",
        "clientid": "clientId-6Vsol46miY",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": "4",
        "keepalive": "60",
        "cleansession": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "2b7ac01b.fc984",
        "type": "ui_group",
        "name": "SENSORS",
        "tab": "99ab8dc5.f435c",
        "order": 1,
        "disp": true,
        "width": "6",
        "collapse": false,
        "className": ""
    },
    {
        "id": "99ab8dc5.f435c",
        "type": "ui_tab",
        "name": "HTTP",
        "icon": "dashboard",
        "order": 1,
        "disabled": false,
        "hidden": false
    }
]


