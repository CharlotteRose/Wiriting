 ### How it began 

It was a riany day in November and I was faced with the tasks of testing some publicly available code that we point our customers to for [High Availability Workflows](https://github.com/yugabyte/yugabyte-db/blob/master/managed/api-examples/python-simple/high-availability.ipynb)


What I eneded up with is detailed below: 

```
  1 import http.client
  2 import json
  3 import os
  4 from pprint import pprint
  5
  6 platform_api_key=('ACTIVE_KEY')
  7 standby_api_key=('STANDBY_KEY')
  8 platform_address = ('10.231.0.169')
  9 standby_address = ('10.231.0.160')
 10 conn = http.client.HTTPSConnection(f"{platform_address}", context=http.client.ssl._create_unverified_context())
 11 standby_conn = http.client.HTTPSConnection(f"{standby_address}", context=http.client.ssl._create_unverified_context())
 12 #ACTIVE
 13 headers = {
 14   'Content-Type': "application/json",
 15   'X-AUTH-YW-API-TOKEN': f"{platform_api_key}"
 16 }
 17 session_info_url = "/api/v1/session_info"
 18 conn.request("GET", session_info_url, headers=headers)
 19 session_info = json.loads(conn.getresponse().read())
 20 print("Active Con Info")
 21 pprint(session_info)
 22 customer_uuid = session_info['customerUUID']
 23 print ("Active UUID")
 24 pprint(customer_uuid)
 25
 26 #STANDBY
 27 standby_headers = {
 28   'Content-Type': "application/json",
 29   'X-AUTH-YW-API-TOKEN': f"{standby_api_key}"
 30 }
 31 session_info_url = "/api/v1/session_info"
 32 standby_conn.request("GET", session_info_url, headers=standby_headers)
 33 session_info = json.loads(standby_conn.getresponse().read())
 34 #pprint(json.loads(standby_conn.getresponse().read()))
 35 print(session_info)
 36
 37 print("GETTING CONFIG DATA, MEOW")
 38
 39 # Generate HA authentication key used for both active and standby
 40 #conn.request("GET", "/api/v1/settings/ha/generate_key", headers=headers)
 41 #cluster_key = json.loads(conn.getresponse().read())
 42 #pprint(cluster_key)
 43 cluster_key=('MjDSyvoK0DzN8g1UWmk7ZoywZELf2Z/xFoyyqpz+AYw=')
 44
 45 # HA CONFIG URL
 46 ha_config_url = "/api/v1/settings/ha/config"
 47
 48 # Get config UUID on active
 49 conn.request("GET", ha_config_url, body=json.dumps(cluster_key), headers=headers)
 50 config_uuid = json.loads(conn.getresponse().read())['uuid']
 51 print ("Active config UUID")
 52 pprint(config_uuid)
 53
 54 # Get config UUID on standby
 55 standby_conn.request("GET", ha_config_url, body=json.dumps(cluster_key), headers=standby_headers)
 56 standby_instance = json.loads(standby_conn.getresponse().read())
 57 print("standby_instance: ")
 58 pprint(standby_instance)
 59 standby_config_uuid = standby_instance['instances'][1]['config_uuid']
 60 print("standby_config_uuid: ")
 61 pprint(standby_config_uuid)
 62 standby_instance_uuid = standby_instance['instances'][1]['uuid']
 63 print("standby_instance_uuid: ")
 64 pprint(standby_instance_uuid)
 65
 66 ## Get the most recent backup
 67 backup_url = f"/api/v1/settings/ha/config/{standby_config_uuid}/backup/list"
 68 standby_conn.request("GET", backup_url, headers=standby_headers)
 69 backup_list = json.loads(standby_conn.getresponse().read())
 70 recent_backup = backup_list[0]
 71 print ("Backup list:")
 72 pprint(recent_backup)
 73
 74 ## Promote standby instance to active
 75 promote_url = f"/api/v1/settings/ha/config/{standby_config_uuid}/instance/{standby_instance_uuid}/promote"
 76 standby_conn.request("POST", promote_url, body=json.dumps({"backup_file": recent_backup}), headers=standby_headers)
 77 pprint(standby_conn.getresponse().read())
 78
 79
 80
```
