```

{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "device": {
      "type": "object",
      "properties": {
        "id": {
          "description": "The device identifier",
          "type": "string"
        },
        "currentTime": {
          "type": "string",
          "pattern": "^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):([0-5][0-9]):([0-5][0-9])(.[0-9]+)?Z$"
        },
        "roles": {
          "type": "object",
          "properties": {
            "ventilatorAlarmSoundMonitor": {
              "type": "boolean"
            },
            "ventilatorDataMonitor": {
              "type": "boolean"
            }
          },
          "required": [
            "ventilatorAlarmSoundMonitor",
            "ventilatorDataMonitor"
          ]
        }
      },
      "required": [
        "id",
        "currentTime",
        "roles"
      ]
    },
    "ventilatorAlarmMonitor": {
      "type": "object",
      "properties": {
        "timestamp": {
          "type": "string",
          "pattern": "^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):([0-5][0-9]):([0-5][0-9])(.[0-9]+)?Z$"
        },
        "status": {
          "type": "object"
        },
        "alerts": {
          "type": "object",
          "properties": {
            "audioAlarm": {
              "type": "boolean"
            }
          },
          "required": [
            "audioAlarm"
          ]
        }
      },
      "required": [
        "timestamp",
        "status",
        "alerts"
      ]
    },
    "ventilatorDataMonitor": {
      "type": "object",
      "properties": {
        "timestamp": {
          "type": "string",
          "pattern": "^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):([0-5][0-9]):([0-5][0-9])(.[0-9]+)?Z$"
        },
        "status": {
          "type": "object",
          "properties": {
            "ieRatio": {
              "type": "object",
              "properties": {
                "value": {
                  "type": "string"
                },
                "uom": {
                  "type": "string",
                  "pattern": "ratio"
                }
              },
              "required": [
                "value",
                "uom"
              ]
            },
            "peakInspiratoryPressure": {
              "type": "object",
              "properties": {
                "value": {
                  "type": "string"
                },
                "uom": {
                  "type": "string",
                  "pattern": "CMH2O"
                }
              },
              "required": [
                "value",
                "uom"
              ]
            },
            "peep": {
              "type": "object",
              "properties": {
                "value": {
                  "type": "string"
                },
                "uom": {
                  "type": "string",
                  "pattern": "CMH2O"
                }
              },
              "required": [
                "value",
                "uom"
              ]
            },
            "respiratoryRateInBreathsPerMinute": {
              "type": "object",
              "properties": {
                "value": {
                  "type": "string"
                },
                "uom": {
                  "type": "string",
                  "pattern": "breathsPerMinute"
                }
              },
              "required": [
                "value",
                "uom"
              ]
            },
            "tidalVolumeIn": {
              "type": "object",
              "properties": {
                "value": {
                  "type": "string"
                },
                "uom": {
                  "type": "string",
                  "pattern": "ml/kg"
                }
              },
              "required": [
                "value",
                "uom"
              ]
            }
          },
          "required": [
            "ieRatio",
            "peakInspiratoryPressure",
            "peep",
            "respiratoryRateInBreathsPerMinute",
            "tidalVolumeIn"
          ]
        },
        "alerts": {
          "type": "object"
        }
      },
      "required": [
        "timestamp",
        "status",
        "alerts"
      ]
    }
  },
  "required": [
    "device",
    "ventilatorAlarmMonitor",
    "ventilatorDataMonitor"
  ]
}
```