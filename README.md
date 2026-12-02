# ssh-wincore2016
Script Pws basique pour l'installation de Openssh sur un Windows server core 2016

Prérequis indispensables : 

	- Accès à internet 

	- Résolution dns  

 

A faire : 

Se connecter en Administrateur LOCAL 

Copier le script dans C:\Users\Administrateur 

Exécuter le script PowerShell (script_openssh.ps1)

Le script ajoute de base le ssh sur le port 22 ( à modifier pour plus de sécurité) et donc ajoute aussi une règle par feu pour ce même port.  




 {
  "title": "SOC | Investigation par entité",
  "description": "V1 ciblée Splunk Cloud Platform 10.5.2605 / ES 8.6.1. Authentication et Endpoint CIM requis ; Network_Traffic et index risk optionnels. Recherche exacte sans résolution des alias. Validation sur instance requise.",
  "inputs": {
    "input_kind": {
      "type": "input.dropdown",
      "title": "Type d’entité",
      "options": {
        "token": "entity_kind",
        "defaultValue": "user",
        "items": [
          {
            "label": "Utilisateur",
            "value": "user"
          },
          {
            "label": "Machine (dest)",
            "value": "machine"
          },
          {
            "label": "IP (src / dest)",
            "value": "ip"
          }
        ]
      }
    },
    "input_entity": {
      "type": "input.text",
      "title": "Valeur exacte — compte, hostname ou IP",
      "options": {
        "token": "entity",
        "defaultValue": "__RENSEIGNER__"
      }
    },
    "input_time": {
      "type": "input.timerange",
      "title": "Période d’investigation",
      "options": {
        "token": "global_time",
        "defaultValue": "-4h,now"
      }
    }
  },
  "defaults": {
    "dataSources": {
      "ds.search": {
        "options": {
          "queryParameters": {
            "earliest": "$global_time.earliest$",
            "latest": "$global_time.latest$"
          }
        }
      }
    }
  },
  "visualizations": {
    "viz_intro": {
      "type": "splunk.markdown",
      "title": "",
      "options": {
        "markdown": "# Investigation SOC\nSaisir une valeur exacte, sélectionner la période puis **Submit**. Machine = champ CIM **dest** ; IP = **src / dest**. Les noms courts, FQDN et comptes UPN ne sont pas fusionnés. Cliquer dans les tableaux pour ouvrir leur recherche source."
      }
    },
    "viz_total": {
      "type": "splunk.singlevalue",
      "title": "Authentifications",
      "options": {},
      "dataSources": {
        "primary": "ds_total"
      }
    },
    "viz_failure": {
      "type": "splunk.singlevalue",
      "title": "Échecs",
      "options": {},
      "dataSources": {
        "primary": "ds_failure"
      }
    },
    "viz_success": {
      "type": "splunk.singlevalue",
      "title": "Succès",
      "options": {},
      "dataSources": {
        "primary": "ds_success"
      }
    },
    "viz_machines": {
      "type": "splunk.singlevalue",
      "title": "Destinations distinctes",
      "options": {},
      "dataSources": {
        "primary": "ds_machines"
      }
    },
    "viz_trend": {
      "type": "splunk.line",
      "title": "Authentifications dans le temps",
      "options": {},
      "dataSources": {
        "primary": "ds_auth_trend"
      },
      "description": "Agrégation par tranches de 5 minutes ; horaires dans le fuseau Splunk de l’utilisateur."
    },
    "viz_auth": {
      "type": "splunk.table",
      "title": "Authentifications | comptes et machines",
      "options": {},
      "dataSources": {
        "primary": "ds_auth_table"
      },
      "description": "100 relations les plus fréquentes. Première/dernière tranche : précision de 5 minutes, pas les heures exactes des événements.",
      "eventHandlers": [
        {
          "type": "drilldown.linkToSearch",
          "options": {
            "type": "auto",
            "newTab": true
          }
        }
      ]
    },
    "viz_process": {
      "type": "splunk.table",
      "title": "Endpoint | processus et commandes",
      "options": {},
      "dataSources": {
        "primary": "ds_process"
      },
      "description": "100 groupes les plus récents. Le champ process contient la commande lorsqu’elle est mappée par la source. Vue IP : uniquement si dest contient cette IP.",
      "eventHandlers": [
        {
          "type": "drilldown.linkToSearch",
          "options": {
            "type": "auto",
            "newTab": true
          }
        }
      ]
    },
    "viz_network": {
      "type": "splunk.table",
      "title": "Réseau | communications",
      "options": {},
      "dataSources": {
        "primary": "ds_network"
      },
      "description": "Optionnel : modèle Network_Traffic requis. Machine : dest uniquement ; aucune attribution automatique hostname ↔ IP.",
      "eventHandlers": [
        {
          "type": "drilldown.linkToSearch",
          "options": {
            "type": "auto",
            "newTab": true
          }
        }
      ]
    },
    "viz_risk": {
      "type": "splunk.table",
      "title": "ES | événements de risque",
      "options": {},
      "dataSources": {
        "primary": "ds_risk"
      },
      "description": "Optionnel : index risk et permissions requis. Événements de risque, pas une liste exhaustive des findings ni leur statut.",
      "eventHandlers": [
        {
          "type": "drilldown.linkToSearch",
          "options": {
            "type": "auto",
            "newTab": true
          }
        }
      ]
    },
    "viz_notes": {
      "type": "splunk.markdown",
      "title": "",
      "options": {
        "markdown": "**Lecture des résultats** : un panneau vide ne prouve pas une absence d’activité. Vérifier mapping CIM, permissions et source de données. Les tables sont plafonnées à 100 groupes ; ouvrir la recherche pour approfondir. Les recherches tstats utilisent summariesonly=false pour ne pas se limiter aux résumés accélérés. Commencer avec une période courte."
      }
    }
  },
  "dataSources": {
    "ds_auth": {
      "type": "ds.search",
      "name": "Authentifications CIM — tranches de 5 minutes",
      "options": {
        "query": "| tstats summariesonly=false fillnull_value=\"(non renseigné)\" count AS events FROM datamodel=Authentication.Authentication WHERE (Authentication.user=$entity|s$ OR Authentication.src=$entity|s$ OR Authentication.dest=$entity|s$) BY _time span=5m Authentication.user Authentication.src Authentication.dest Authentication.action Authentication.app\n| rename Authentication.* AS *\n| where ($entity_kind|s$=\"user\" AND lower(user)=lower($entity|s$)) OR ($entity_kind|s$=\"machine\" AND lower(dest)=lower($entity|s$)) OR ($entity_kind|s$=\"ip\" AND (src=$entity|s$ OR dest=$entity|s$))"
      }
    },
    "ds_total": {
      "type": "ds.chain",
      "name": "total",
      "options": {
        "query": "| stats sum(events) AS valeur | fillnull value=0 valeur",
        "extend": "ds_auth"
      }
    },
    "ds_failure": {
      "type": "ds.chain",
      "name": "failure",
      "options": {
        "query": "| where action=\"failure\" | stats sum(events) AS valeur | fillnull value=0 valeur",
        "extend": "ds_auth"
      }
    },
    "ds_success": {
      "type": "ds.chain",
      "name": "success",
      "options": {
        "query": "| where action=\"success\" | stats sum(events) AS valeur | fillnull value=0 valeur",
        "extend": "ds_auth"
      }
    },
    "ds_machines": {
      "type": "ds.chain",
      "name": "machines",
      "options": {
        "query": "| where dest!=\"(non renseigné)\" | stats dc(dest) AS valeur",
        "extend": "ds_auth"
      }
    },
    "ds_auth_trend": {
      "type": "ds.chain",
      "name": "Activité par résultat",
      "options": {
        "query": "| timechart span=5m sum(events) AS événements BY action",
        "extend": "ds_auth"
      }
    },
    "ds_auth_table": {
      "type": "ds.chain",
      "name": "Relations d’authentification",
      "options": {
        "query": "| stats sum(events) AS événements min(_time) AS première_tranche max(_time) AS dernière_tranche BY user src dest action app | sort 100 - événements | convert ctime(première_tranche) ctime(dernière_tranche)",
        "extend": "ds_auth"
      }
    },
    "ds_process": {
      "type": "ds.search",
      "name": "Processus CIM — 100 groupes les plus récents",
      "options": {
        "query": "| tstats summariesonly=false fillnull_value=\"(non renseigné)\" count AS événements min(_time) AS première_observation max(_time) AS dernière_observation FROM datamodel=Endpoint.Processes WHERE (Processes.user=$entity|s$ OR Processes.dest=$entity|s$) BY Processes.user Processes.dest Processes.process_name Processes.parent_process_name Processes.process\n| rename Processes.* AS *\n| where ($entity_kind|s$=\"user\" AND lower(user)=lower($entity|s$)) OR ($entity_kind|s$=\"machine\" AND lower(dest)=lower($entity|s$)) OR ($entity_kind|s$=\"ip\" AND (dest=$entity|s$ OR dest=$entity|s$))\n| sort 100 - dernière_observation\n| convert ctime(première_observation) ctime(dernière_observation)\n| table première_observation dernière_observation user dest process_name parent_process_name process événements"
      }
    },
    "ds_network": {
      "type": "ds.search",
      "name": "Réseau CIM — 100 relations les plus fréquentes",
      "options": {
        "query": "| tstats summariesonly=false fillnull_value=\"(non renseigné)\" count AS événements FROM datamodel=Network_Traffic.All_Traffic WHERE (All_Traffic.user=$entity|s$ OR All_Traffic.src=$entity|s$ OR All_Traffic.dest=$entity|s$) BY All_Traffic.user All_Traffic.src All_Traffic.dest All_Traffic.dest_port All_Traffic.transport All_Traffic.action\n| rename All_Traffic.* AS *\n| where ($entity_kind|s$=\"user\" AND lower(user)=lower($entity|s$)) OR ($entity_kind|s$=\"machine\" AND lower(dest)=lower($entity|s$)) OR ($entity_kind|s$=\"ip\" AND (src=$entity|s$ OR dest=$entity|s$))\n| sort 100 - événements\n| table user src dest dest_port transport action événements"
      }
    },
    "ds_risk": {
      "type": "ds.search",
      "name": "Événements de risque ES — index risk, 100 derniers",
      "options": {
        "query": "index=risk (risk_object=$entity|s$ OR user=$entity|s$ OR src=$entity|s$ OR dest=$entity|s$)\n| where ($entity_kind|s$=\"user\" AND (lower(user)=lower($entity|s$) OR (risk_object_type=\"user\" AND lower(risk_object)=lower($entity|s$)))) OR ($entity_kind|s$=\"machine\" AND (lower(dest)=lower($entity|s$) OR (risk_object_type=\"system\" AND lower(risk_object)=lower($entity|s$)))) OR ($entity_kind|s$=\"ip\" AND (src=$entity|s$ OR dest=$entity|s$ OR risk_object=$entity|s$))\n| sort 100 - _time\n| eval heure=strftime(_time,\"%Y-%m-%d %H:%M:%S %Z\")\n| table heure risk_object risk_object_type risk_score source risk_message user src dest"
      }
    }
  },
  "layout": {
    "tabs": {
      "items": [
        {
          "layoutId": "layout_investigation",
          "label": "Investigation"
        }
      ]
    },
    "layoutDefinitions": {
      "layout_investigation": {
        "type": "absolute",
        "options": {
          "width": 1440,
          "height": 1960,
          "display": "auto-scale"
        },
        "structure": [
          {
            "item": "viz_intro",
            "type": "block",
            "position": {
              "x": 20,
              "y": 15,
              "w": 1400,
              "h": 125
            }
          },
          {
            "item": "viz_total",
            "type": "block",
            "position": {
              "x": 20,
              "y": 155,
              "w": 335,
              "h": 130
            }
          },
          {
            "item": "viz_failure",
            "type": "block",
            "position": {
              "x": 375,
              "y": 155,
              "w": 335,
              "h": 130
            }
          },
          {
            "item": "viz_success",
            "type": "block",
            "position": {
              "x": 730,
              "y": 155,
              "w": 335,
              "h": 130
            }
          },
          {
            "item": "viz_machines",
            "type": "block",
            "position": {
              "x": 1085,
              "y": 155,
              "w": 335,
              "h": 130
            }
          },
          {
            "item": "viz_trend",
            "type": "block",
            "position": {
              "x": 20,
              "y": 305,
              "w": 1400,
              "h": 265
            }
          },
          {
            "item": "viz_auth",
            "type": "block",
            "position": {
              "x": 20,
              "y": 590,
              "w": 1400,
              "h": 300
            }
          },
          {
            "item": "viz_process",
            "type": "block",
            "position": {
              "x": 20,
              "y": 910,
              "w": 1400,
              "h": 330
            }
          },
          {
            "item": "viz_network",
            "type": "block",
            "position": {
              "x": 20,
              "y": 1260,
              "w": 1400,
              "h": 280
            }
          },
          {
            "item": "viz_risk",
            "type": "block",
            "position": {
              "x": 20,
              "y": 1560,
              "w": 1400,
              "h": 255
            }
          },
          {
            "item": "viz_notes",
            "type": "block",
            "position": {
              "x": 20,
              "y": 1835,
              "w": 1400,
              "h": 105
            }
          }
        ]
      }
    },
    "globalInputs": [
      "input_kind",
      "input_entity",
      "input_time"
    ],
    "options": {
      "submitButton": true,
      "submitOnDashboardLoad": false
    }
  }
}
 



index="TON_INDEX" sourcetype="SOURCETYPE_AGENTS"
| spath
| eval nt_host=lower(trim(computerName))
| eval date_agent=replace(replace(lastActiveDate, "[.][0-9]+", ""), "Z$", "+0000")
| eval _time=strptime(date_agent, "%Y-%m-%dT%H:%M:%S%z")
| where isnotnull(nt_host) AND nt_host!="" AND isnotnull(_time)
| stats max(_time) AS ari_lastdetect
        latest(osName) AS os
        latest(osType) AS os_platform
        latest(machineType) AS asset_class
        BY nt_host
| eval lastseen=ari_lastdetect
| eval asset_type=case(
    lower(asset_class)="server", "server",
    in(lower(asset_class), "desktop", "laptop", "workstation"), "workstation"
  )





| tstats fillnull_value="(absent)" count AS evenements
  FROM datamodel=Risk.All_Risk
  WHERE All_Risk.risk_object_type="system"
    AND All_Risk.risk_object IN ("pc1", "PC1", "pc1.domain.local", "PC1.DOMAIN.LOCAL")
  BY All_Risk.risk_object All_Risk.normalized_risk_object
| rename All_Risk.risk_object AS nom_emis
         All_Risk.normalized_risk_object AS nom_normalise
| table nom_emis nom_normalise evenements




index=_internal sourcetype=splunkd earliest=-24h component=* log_level=*
| head 20
| eval smart_description=case(
    component="DistributedPeer" AND like(_raw, "%Unable to get server info from%"),
        printf("Sur %s, Splunk n’a pas pu récupérer les informations d’un serveur pair.", host),
    log_level="ERROR",
        printf("Sur %s, le composant %s a signalé une erreur.", host, component),
    log_level="WARN",
        printf("Sur %s, le composant %s a émis un avertissement.", host, component),
    true(),
        printf("Sur %s, le composant %s a écrit un message de niveau %s.", host, component, log_level)
)
| table _time smart_description _raw





index="indexS1" sourcetype="sentinelone:channel:agents"
| spath
| eval nt_host=lower(trim(computerName))
| where isnotnull(nt_host) AND nt_host!="" AND nt_host!="-"
| dedup nt_host sortby -_indextime -_time
| eval s1_interface=json_array_to_mv(json_extract(_raw,"networkInterfaces"))
| fields nt_host s1_interface
| fields - _raw
| mvexpand s1_interface
| spath input=s1_interface path=inet{} output=ip
| spath input=s1_interface path=physical output=mac
| mvexpand ip
| eval ip=replace(trim(ip),"/[0-9]+$",""),
       mac=replace(lower(trim(mac)),"-",":")
| where cidrmatch("192.0.2.0/24",ip)
| eval mac=if(
    match(mac,"^([0-9a-f]{2}:){5}[0-9a-f]{2}$")
    AND mac!="00:00:00:00:00:00"
    AND mac!="ff:ff:ff:ff:ff:ff",
    mac,
    null()
  )
| eventstats dc(nt_host) AS postes_par_ip BY ip
| eventstats dc(nt_host) AS postes_par_mac BY mac
| where postes_par_ip=1
| eval mac=if(postes_par_mac=1,mac,null())
| stats values(ip) AS ip values(mac) AS mac BY nt_host
| where mvcount(ip)=1
| eval ip=mvindex(ip,0),
       mac=if(mvcount(mac)=1,mvindex(mac,0),null())
| table nt_host ip mac




index="indexS1" sourcetype="sentinelone:channel:agents"
| spath
| eval nt_host=lower(trim(computerName))
| where isnotnull(nt_host) AND nt_host!="" AND nt_host!="-"
| dedup nt_host sortby -_indextime -_time
| eval s1_interface=json_array_to_mv(json_extract(_raw,"networkInterfaces"))
| fields nt_host s1_interface
| fields - _raw
| mvexpand s1_interface
| eval inet=trim(json_extract(s1_interface,"inet")),
       mac=replace(lower(trim(json_extract(s1_interface,"physical"))),"-",":")
| eval ip=if(substr(inet,1,1)="[",json_array_to_mv(inet),inet)
| mvexpand ip
| eval ip=replace(trim(ip),"/[0-9]+$","")
| where cidrmatch("0.0.0.0/0",ip)
    AND NOT (
        cidrmatch("0.0.0.0/8",ip)
        OR cidrmatch("127.0.0.0/8",ip)
        OR cidrmatch("169.254.0.0/16",ip)
        OR cidrmatch("224.0.0.0/4",ip)
        OR cidrmatch("240.0.0.0/4",ip)
    )
| eval mac=if(
    match(mac,"^([0-9a-f]{2}:){5}[0-9a-f]{2}$")
    AND mac!="00:00:00:00:00:00" AND mac!="ff:ff:ff:ff:ff:ff",
    mac,
    null()
  )
| eventstats dc(nt_host) AS postes_par_ip BY ip
| eventstats dc(nt_host) AS postes_par_mac BY mac
| where postes_par_ip=1
| eval mac=if(postes_par_mac=1,mac,null())
| stats values(ip) AS ip values(mac) AS mac BY nt_host
| where mvcount(ip)=1
| eval ip=mvindex(ip,0),
       mac=if(mvcount(mac)=1,mvindex(mac,0),null())
| table nt_host ip mac



index="indexS1" sourcetype="sentinelone:channel:agents"
| spath
| eval nt_host=lower(trim(computerName))
| where isnotnull(nt_host) AND nt_host!=""
| dedup nt_host
| eval interface=json_array_to_mv(json_extract(_raw,"networkInterfaces"))
| fields nt_host interface
| fields - _raw
| mvexpand interface
| eval inet=trim(json_extract(interface,"inet")),
       mac=lower(trim(json_extract(interface,"physical")))
| eval ip=if(substr(inet,1,1)="[",json_array_to_mv(inet),inet)
| mvexpand ip
| eval ip=replace(trim(ip),"/[0-9]+$","")
| where isnotnull(ip) AND ip!=""
| stats dc(nt_host) AS nb_postes values(nt_host) AS nt_host values(mac) AS mac BY ip
| where nb_postes=1
| eval nt_host=mvindex(nt_host,0), mac=if(mvcount(mac)=1,mvindex(mac,0),null())
| table ip nt_host mac



index="indexS1" sourcetype="sentinelone:channel:agents"
| spath
| eval nt_host=lower(trim(computerName))
| where isnotnull(nt_host) AND nt_host!=""
| dedup nt_host
| eval interface=json_array_to_mv(json_extract(_raw,"networkInterfaces"))
| fields nt_host interface
| fields - _raw
| mvexpand interface
| spath input=interface path=inet{} output=ip
| spath input=interface path=physical output=mac
| mvexpand ip
| eval ip=trim(ip), mac=lower(trim(mac))
| where isnotnull(ip) AND ip!=""
| stats dc(nt_host) AS nb_postes first(nt_host) AS nt_host values(mac) AS mac BY ip
| where nb_postes=1
| eval mac=if(mvcount(mac)=1,mvindex(mac,0),null())
| table ip nt_host mac


index="VOTRE_INDEX" host="VOTRE_POSTE" earliest=-15m source="*Sysmon/Operational" (EventCode=1 OR EventID=1)
| where isnotnull(ProcessGuid) AND isnotnull(ParentProcessGuid)
| eval parent=ParentImage." (".ParentProcessGuid.")", child=Image." (".ProcessGuid.")"
| eval detail=strftime(_time,"%H:%M:%S")." ".coalesce(CommandLine,Image)
| pstree parent=parent child=child detail=detail spaces=100
| table tree