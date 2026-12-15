Alternative FortiManager APIs
=============================

FortiManager GUI API
--------------------

Introduction to FortiManager GUI API
++++++++++++++++++++++++++++++++++++

When should you use this API?

Typically, you'll need to use it when the FortiManager JSON API does not provide
an *endpoint* for an operation that is available in the FortiManager GUI.

.. warning::

   - This API is not official and may be modified without prior notice

   - Use it only when the FortiManager JSON API cannot fulfill your needs

   - In any case, please consult your Fortinet technical contact to verify if
     there are any supported alternative methods

How to Login?
+++++++++++++

Use the following request to retrieve and save the session cookies:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_auth
         Content-Type: application/json

         {
           "method": "login",
           "url": "/gui/userauth",
           "params": {
             "secretkey": "fortinet",
             "logintype": 0,
             "username": "devops"
           }
         }

      .. note::

         - ``username`` and ``secretkey`` refer to a declared FortiManager
           administrator and the corresponding password.
         - The ``Content-Type`` header is mandatory.

   .. tab-item:: RESPONSE

      .. code-block:: text

         200 OK
         Date: Fri, 30 Aug 2024 06:31:33 GMT
         Cache-Control: no-store,no-cache,must-revalidate
         Expires: -1
         Pragma: no-cache
         Set-Cookie: CURRENT_SESSION=d1RnYgP7204uiYezuDfoSQ2KHdsJdrMawvo1h8D28thDHUPXl8SNinWC3cEj7w2VVcM0CSYlTz0Y9u62d1D4Kw==; Path=/; HttpOnly; SameSite=Strict; Secure; Version=1, auth_state=; Path=/; Secure; Version=1, remoteauth=; Path=/; Secure; Version=1, HTTP_CSRF_TOKEN=5XZchgLl1faoaKobfowPdMfTLsqTRVo; Path=/; Secure; Version=1
         X-Frame-Options: SAMEORIGIN
         Upgrade: h2
         Connection: Upgrade
         Vary: Accept-Encoding
         Strict-Transport-Security: max-age=63072000
         X-UA-Compatible: IE=Edge
         X-XSS-Protection: 1; mode=block
         X-Content-Type-Options: nosniff
         Content-Security-Policy: frame-ancestors 'none'; object-src 'none'; script-src 'self';
         Transfer-Encoding: chunked
         Content-Type: application/json

         {
           "result": [
             {
               "data": null,
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/userauth"
             }
           ]
         }

A corresponding ``curl`` command could be:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: shell

         curl -k -s -c cookie.jar \
           -H "Content-Type: application/json" \
           https://${fmg_ip}/cgi-bin/module/flatui_auth \
           -d @login.json

      .. note::

         - It is important to save the returned cookies in the ``cookie.jar``
           file. They will have to be re-used in subsequent calls.

         - ``login.json`` file is with the following content:

           .. code-block:: json

             {
               "method": "login",
               "url": "/gui/userauth",
               "params": {
                 "secretkey": "fortinet",
                 "logintype": 0,
                 "username": "devops"
               }
             }

.. warning::

   Remember to reuse the cookies returned during the login operation for **all
   subsequent requests**.

   You must also set the ``Xsrf-Token`` header using the value from the
   ``HTTP_CSRF_TOKEN`` captured during login.

   The ``Xsrf-Token`` header is required for all ``POST`` requests, such as the
   *Logout* operation.

   While it is not required for ``GET`` requests, including the ``Xsrf-Token``
   header in them is harmless and may be considered good practice.

   Based on the response above, the ``Xsrf-Token`` header should be set using
   the value of the ``HTTP_CSRF_TOKEN`` cookie as follows:

   .. code-block:: text

      Xsrf-Token: 5XZchgLl1faoaKobfowPdMfTLsqTRVo

   In the following examples, this value is shown as ``<csrf_token>`` (or
   ``${csrf_token}`` in shell commands).

How to Logout?
++++++++++++++

Use the following request to logout from your FortiManager:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/p/logout-api/
         Content-Type: application/json
         Xsrf-Token: <csrf_token>
         X-Csrf-Token: ezhD6yzSJYqaHGd48GA956ly9eV88v7sGT3kXjiI8lzDbj57RgvrHzjOgGxozxEm6kXmraRXrTTUMT5ox+CeyA==
         Referer: https://<fmg_ip>

      .. note::

         - Don't forget the trailing slash in the URL!

         - You have include the ``Xsrf-Token`` header as set during the login
           operation (see :ref:`How to Login?`).

         - You need to use the ``Referer`` header; in this case, setting it with
           the HTTPS URL of the FortiManager IP address is sufficient

   .. tab-item:: RESPONSE

      .. code-block:: text

         200 OK
         Date: Fri, 30 Aug 2024 07:11:54 GMT
         X-Frame-Options: SAMEORIGIN
         Content-Language: en
         Vary: Cookie,Accept-Encoding
         X-Content-Type-Options: nosniff
         Referrer-Policy: strict-origin-when-cross-origin
         Cross-Origin-Opener-Policy: same-origin-allow-popups
         Strict-Transport-Security: max-age=63072000
         X-UA-Compatible: IE=Edge
         X-XSS-Protection: 1; mode=block
         Content-Security-Policy: frame-ancestors 'none'; object-src 'none'; script-src 'self';
         Transfer-Encoding: chunked
         Content-Type: application/json; charset=UTF-8

         {
           "result": [
             {
               "status": {
                 "code": 0
               },
               "data": {}
             }
           ]
         }

How to get the License Information
++++++++++++++++++++++++++++++++++

This is to get most of the information exposed in the *License Information* widget of the *Dashboard* page:

.. thumbnail:: images/019_flatui_proxy/image_001.png

To find the URL used by the FortiManager GUI:

- Open the browser's developer tool
- Click the refresh icon as shown below:

  .. thumbnail:: images/019_flatui_proxy/image_002.png

The following example shows how to get the license information:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         GET https://<fmg_ip>/cgi-bin/module/flatui/SysDashboard?action=read&type=license
         Xsrf-Token: <csrf_token>

      An equivalent ``curl`` command:

      .. code-block:: shell

         curl -s -k -b cookie.jar \
           -H "Xsrf-Token: ${csrf_token}" \
           "https://${fmg_ip}/cgi-bin/module/flatui/SysDashboard?action=read&type=license" | jq

      .. note::

         Login to FortiManager first (see section :ref:`How to Login?`).

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "adom_enabled": 1,
           "faz_status": 1,
           "is_vm": 1,
           "is_vm_trial_lic": 0,
           "valid": 1,
           "duplicate_license": 0,
           "has_vmmeter": 1,
           "fortimeter_lic": "None",
           "type": 9,
           "max_num_dev": 100,
           "current_num_dev": 50,
           "dev_num_count": {
             "fap_cnt": {
               "label": "FortiAPs",
               "val": 3
             },
             "fex_cnt": {
               "label": "FortiExtenders",
               "val": 1
             },
             "fgt_cnt": {
               "label": "FortiGates/Logging Devices",
               "val": 50
             },
             "fsw_cnt": {
               "label": "FortiSwitches",
               "val": 1
             }
           },
           "enc_type": 3,
           "max_num_adom": 25,
           "max_gb_day": "5",
           "used_gb_day": "0#0.0",
           "used_gb_day_history": [
             {
               "date": "Today",
               "used": "0.00 GB",
               "is_exceed": 0
             },
             {
               "date": "Aug 08, 2023",
               "used": "0.00 GB",
               "is_exceed": 0
             },
             {
               "date": "Aug 07, 2023",
               "used": "0.00 GB",
               "is_exceed": 0
             },
             {
               "date": "Aug 06, 2023",
               "used": "0.00 GB",
               "is_exceed": 0
             },
             {
               "date": "Aug 05, 2023",
               "used": "0.00 GB",
               "is_exceed": 0
             },
             {
               "date": "Aug 04, 2023",
               "used": "0.00 GB",
               "is_exceed": 0
             },
             {
               "date": "Aug 03, 2023",
               "used": "0.00 GB",
               "is_exceed": 0
             }
           ],
           "max_disk": "1.00 TB",
           "used_disk": "0#59.24 GB",
           "max_disk_gb": "1024",
           "used_disk_gb": "59.240234",
           "en_com_fgd_svr": 1,
           "usg": 1,
           "usg_has_lic": 0,
           "account_id": "foo@bar.com",
           "company": "Fortinet",
           "licenses": {
             "ENHN": {
               "css": "ok",
               "txt": "24x7 Support (Expires 2026-05-25)",
               "status": "ok"
             },
             "AVEN": {
               "css": "warning-red",
               "txt": "Expired (Expires 2023-04-29)",
               "status": "warning-red"
             },
             "ADOM": {
               "css": "ok",
               "txt": "Web/Online Support (Expires 2026-05-25)",
               "status": "ok"
             },
             "SPRT": {
               "css": "ok",
               "txt": "24x7 Support (Expires 2026-05-25)",
               "status": "ok"
             },
             "VMLS": {
               "css": "ok",
               "txt": "Web/Online Support (Expires 2026-05-25)",
               "status": "ok"
             },
             "NIDS": {
               "css": "warning-red",
               "txt": "Expired (Expires 2023-04-29)",
               "status": "warning-red"
             },
             "FRVS": {
               "css": "ok",
               "txt": "Web/Online Support (Expires 2026-05-25)",
               "status": "ok"
             },
             "COMP": {
               "css": "ok",
               "txt": "24x7 Support (Expires 2026-05-25)",
               "status": "ok"
             },
             "AVDB": {
               "css": "warning-red",
               "txt": "Expired (Expires 2023-04-29)",
               "status": "warning-red"
             },
             "FMWR": {
               "css": "ok",
               "txt": "Web/Online Support (Expires 2026-05-25)",
               "status": "ok"
             }
           }
         }

How to get the FortiManager Event Logs?
+++++++++++++++++++++++++++++++++++++++

This will return the logs usually displayed in the FortiManager GUI under the
**System Settings** > **Event Logs** as shown in the image below:

.. thumbnail:: images/alternative_fortimanager_api/image_002.png

The following example shows how to return 10K event logs captured on August
19th, 2025 between 8:19:54pm and 9:19:53pm using a structured format:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "get",
           "url": "/gui/sys/event-log",
           "params": {
             "showRaw": 0,
             "startIndex": 0,
             "results": 10000,
             "key": "elog",
             "search": "1|1|2025-08-19!2025-08-19|5|0|0#2|1|20:19:54!21:19:53|5|0|0",
             "type": "sslog",
             "adom_to_read": ""
           }
         }

      .. note::

         - ``showRaw`` is for instructing to return the log in a structured
           format (``0``) or in a raw format (``1``).

         - The ``startIndex`` parameter is used to specify the starting point
           for the logs to be returned. This is useful for pagination.

         - The ``search`` parameter is used to filter the logs based on the
           date and time range. The format is as follows:

           - `1|1|YYYY-MM-DD!YYYY-MM-DD|5|0|0`: Date range
           - `2|1|HH:MM:SS!HH:MM:SS|5|0|0`: Time range

           Keep it empty (i.e., ``""``) if you want all event logs.

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": {
                 "filterList": "date,time,level,user,subtype,operation,performed_on,changes,desc,message,adom-1,1,0,0,0,0,0,0,0,0,0",
                 "records": [
                   {
                     "adom": "",
                     "changes": "Switched from ADOM root",
                     "date": "2025-08-19",
                     "desc": "Device Manager dvm log at information level",
                     "level": "information",
                     "msg": "",
                     "operation": "Switch to new ADOM",
                     "performed_on": "demo",
                     "subtype": "dvm",
                     "time": "21:19:42",
                     "user": "admin-GUI(172.26.153.7)"
                   },
                   {"...": "..."},
                   {
                     "adom": "",
                     "changes": "Receive an update package from fds(00033.00067-2508190155): 05004000NIDS02200(IPS Meta-Data), version:00033.00067-2508190155",
                     "date": "2025-08-19",
                     "desc": "Package update response from FortiGuard server received",
                     "level": "information",
                     "msg": "Receive an update package from fds(00033.00067-2508190155): 05004000NIDS02200(IPS Meta-Data), version:00033.00067-2508190155",
                     "operation": "Update Response",
                     "performed_on": "usfds1.fortinet.com",
                     "subtype": "fgd",
                     "time": "20:23:33",
                     "user": "update_manager"
                   }
                 ],
                 "subTypeList": "unknown,system,fgfm,devcfg,glbcfg,scrmgr,webport,scfw,scply,scvpn,epmgr,rev,dm,rtmon,lrmgr,ha,fmwmgr,fgd,fctmgr,fmlmgr,iolog,objcfg,dvm,fmgws,faz,logd,fips,devops,fazsys,logdev,logging,logfile,report,eventmgmt,logdb,hcache,diskquota,fortiview,ediscovery,fazha,incident,controller,unknown",
                 "totalNumber": 198
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/sys/event-log"
             }
           ]
         }

How to generate a FortiManager CSR using FortiManager GUI API?
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

This is to generate a Certificate Signing Request (CSR) for the FortiManager.
Something equivalent to the following FortiManager CLI command:

.. code-block:: text

   execute certificate local generate fmg_76_interim 2048 fmg-76-interim.cmm.fortilab.net FR PACA NICE FTNT CSE jpforcioli@forinet.com

The following example shows how to generate a Certificate Signing Request for
the FortiManager using its GUI API:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "post",
           "url": "/gui/sys/certificate/generate",
           "params": {
             "gen_name": "fmg_76_interim",
             "id_type": 1,
             "gen_subject": "fmg_76_interim",
             "gen_unit": ["CSE"],
             "gen_org": "FTNT",
             "gen_city": "NICE",
             "gen_state": "PACA",
             "gen_country": "FR",
             "gen_email": "foo@bar.com",
             "gen_subj_alt_name": "fmg-76-interim.cmm.fortilab.net",
             "key_type": 1,
             "gen_size": 2048,
             "curve_name": "secp256r1",
             "enroll_method": 0,
             "gen_url": "",
             "challenge_password": ""
           }
         }

      .. note::

         - The ``gen_name`` is the name of the CSR to be generated.
         - The ``gen_subject`` is the subject of the CSR.
         - The ``gen_subj_alt_name`` is the Subject Alternative Name (SAN) of
           the CSR.
         - The ``key_type`` can be either ``1`` for RSA or ``2`` for ECC.
         - The ``gen_size`` is the key size in bits (e.g., 2048).
         - The ``curve_name`` is used only if you choose ECC as key type.
         - The ``id_type`` can be:

           - `0`: for *Host IP*
           - `1`: for *Domain Name*
           - `2`: for *Email*

           In all cases, the corresponding value has to be placed in the
           `gen_subject`` field.

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": null,
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/sys/certificate/generate"
             }
           ]
         }

How to import a signed certificated back using FortiManager GUI API?
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

To import a signed certificate back into FortiManager, you will need to use the
FortiManager GUI API. The JSON API does not provide an endpoint for this
operation.

The following example shows how to import a signed certificate named
``fmg_76_interim`` using the FortiManager GUI API:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: shell

         curl -s -k -b cookie.jar \
           -H "Xsrf-Token: ${csrf_token}" \
           https://${fmg_ip}/flatui/api/gui/system/certification/local \
           -F "cert_name=fmg_76_interim" \
           -F "cert_key_name=" \
           -F "password=" \
           -F "csrfmiddlewaretoken=${csrf_token}" \
           -F "csrf_token=${csrf_token}" \
           -F "filepath=@foobar.crt" | jq

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": null,
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/system/certification/local"
             }
           ]
         }

How to import a floor plan image?
+++++++++++++++++++++++++++++++++

This is to upload a floor plan image for an existing floor map entry. The
floor map entry must exist prior to uploading its floor plan image (see
:ref:`How to add a floor map entry?`).

The following example shows how to upload the ``sample-floorplan.png`` image
using the FortiManager GUI API:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: shell

         curl -v -s -k -b cookie.jar \
           -H "Xsrf-Token: ${csrf_token}" \
           -X POST \
           https://${fmg}:${port}/flatui/api/gui/adoms/<adom_oid>/floormap/import \
           -F "floorname=location_001::building_name_001::1_floormap" \
           -F "type=png" \
           -F "width=843" \
           -F "height=194" \
           -F "csrfmiddlewaretoken=${csrf_token}" \
           -F "csrf_token=${csrf_token}" \
           -F "filepath=@sample-floorplan.png;type=image/png" | jq

      .. note::

         - ``<adom_oid>`` in the URL is the ADOM OID hosting the floor map;
           see :ref:`How to get the ADOM OID?` for how to get it.
         - ``floorname`` is the ``map-path`` of the floor map entry, i.e.
           ``<location>::<building>::<entry>``.
         - ``type``, ``width`` and ``height`` describe the uploaded image.
         - Don't forget the cookies from the login operation (see
           :ref:`How to Login?`) and the ``Xsrf-Token`` header.

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": {
                 "name": "1_floormap",
                 "oid": 18368
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": "OK"
               },
               "url": "/gui/adoms/<adom_oid>/floormap/import"
             }
           ]
         }

How to get the FortiManager Uptime?
+++++++++++++++++++++++++++++++++++

The following example shows how to get the FortiManager uptime using the
FortiManager GUI API:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "get",
           "url": "/gui/sys/uptime"
         }

   .. tab-item:: RESPONSE

      .. code-block:: json
         :emphasize-lines: 27

         {
           "result": [
             {
               "data": {
                 "admin": {
                   "admin": "devops",
                   "num": 5
                 },
                 "adom": true,
                 "adomconfigable": 1,
                 "bkptime": "Fri Apr 11 17:04:43 2025\n",
                 "fazfeature": 0,
                 "fips_mode": 0,
                 "fwversion": "v7.6.4-build3525 250521 (Interim)",
                 "ha": {
                   "mode": {
                     "txt": "Standalone",
                     "val": 0
                   }
                 },
                 "hostname": "fmg-76-interim",
                 "offlineMode": 0,
                 "platform": "FMG-VM64",
                 "sn": "FMG-VMREDACTED56",
                 "systemstamp": "1748491302",
                 "systimeStr": "Thu May 29 2025 06:01:42|CEST",
                 "uptimeSeconds": 632198
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/sys/info"
             }
           ]
         }

How to get the available package versions?
++++++++++++++++++++++++++++++++++++++++++

This is a pre-requisite for the section :ref:`How to set the package version?`.

The following example shows how to get the available package versions for the
*IPS Signature Database (Regular)* (``07006000NIDS02405``) object, using the
FortiManager GUI API:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "get",
           "url": "/gui/adom/um/package/version",
           "params": {
             "key": "07006000NIDS02405"
           }
         }

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": {
                 "versions": [
                   {
                     "id": "latest",
                     "text": "Latest"
                   },
                   {
                     "id": 2228305,
                     "text": "34.00081 (2025-09-10 01:33:00)"
                   },
                   {
                     "id": 2228304,
                     "text": "34.00080 (2025-09-09 00:35:00)"
                   },
                   {
                     "id": 2228303,
                     "text": "34.00079 (2025-09-06 00:38:00)"
                   },
                   {
                     "id": 2228302,
                     "text": "34.00078 (2025-09-04 01:49:00)"
                   },
                   {
                     "id": 2228301,
                     "text": "34.00077 (2025-09-03 00:56:00)"
                   },
                   {
                     "id": 2228300,
                     "text": "34.00076 (2025-09-02 01:48:00)"
                   },
                   {
                     "id": 2228299,
                     "text": "34.00075 (2025-08-30 00:34:00)"
                   },
                   {
                     "id": 2228297,
                     "text": "34.00073 (2025-08-28 01:52:00)"
                   }
                 ]
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/adom/um/package/version"
             }
           ]
         }

You can now use the returned `id` for setting the package version.

How to set the package version?
+++++++++++++++++++++++++++++++

This is when you want to set the package version that FortiManager acting as a
FDS server will serve to its managed FortiGate devices:

.. thumbnail:: images/alternative_fortimanager_api/image_003.png

The following example shows how to set the package version for the *IPS
Signature Database (Regular)* (``07006000NIDS02405``) object using the FortiManager GUI API:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "change",
           "url": "/gui/adom/um/package/version",
           "params": {
             "key": "07006000NIDS02405",
             "version": 2228300
           }
         }

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": {
                 "msg": "",
                 "status": "ok"
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/adom/um/package/version"
             }
           ]
         }

How to get session information?
+++++++++++++++++++++++++++++++

Caught in #0643655.

The following example shows how to get the current session information:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "get",
           "url": "/gui/sys/session"
         }

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": {
                 "admin_adom": "root",
                 "admin_prof": "Super_User",
                 "admin_user": "admin",
                 "adom_list": [],
                 "adom_override": 0,
                 "login_user": "admin"
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/sys/session"
             }
           ]
         }

How to get an installation log for a given task?
++++++++++++++++++++++++++++++++++++++++++++++++

You need the task ID and the device OID :-)

The following example shows how to retrieve the installation log for an
installation made against device with the ``39590`` OID. The corresponding task
ID is ``2243``:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "get",
           "url": "/gui/deployment/adom/devices/39590/tasks/2243/log/preview"
         }

      .. note::

         - ``39590`` is the OID of the device.
         - ``2243`` is the task ID.

   .. tab-item:: RESPONSE

      .. code-block:: text

         Starting log (Run on device)


         Start installing
         fgt-001  config endpoint-control fctems
         fgt-001 (fctems)  edit 1
         fgt-001 (1)  set cloud-authentication-access-key ************
         Provided string is not an EMS Cloud access key. Please provide a EMS Cloud access key.
         (Length should be 20, provided string length is 10)
         node_check_object fail! for cloud-authentication-access-key 0123456789

         value parse error before '0123456789'
         Command fail. Return code -61
         fgt-001 (1)  next
         fgt-001 (fctems)  edit 2
         fgt-001 (2)  set name "ems_002"
         fgt-001 (2)  set fortinetone-cloud-authentication enable
         fgt-001 (2)  set status enable
         fgt-001 (2)  set cloud-authentication-access-key ************
         Provided string is not an EMS Cloud access key. Please provide a EMS Cloud access key.
         (Length should be 20, provided string length is 10)
         node_check_object fail! for cloud-authentication-access-key 0123456789

         value parse error before '0123456789'
         Command fail. Return code -61
         fgt-001 (2)  next
         Cannot configure two duplicate FortiCloud EMS. Global EMS entry '1' has the same access key (empty key).
         object set operator error, -15 discard the setting
         Command fail. Return code 1
         fgt-001 (fctems)  edit 3
         fgt-001 (3)  set name "ems_NNN"
         fgt-001 (3)  set fortinetone-cloud-authentication enable
         fgt-001 (3)  set status enable
         fgt-001 (3)  next
         Cannot configure two duplicate FortiCloud EMS. Global EMS entry '1' has the same access key (empty key).
         object set operator error, -15 discard the setting
         Command fail. Return code 1
         fgt-001 (fctems)  end
         fgt-001  config system zone
         fgt-001 (zone)  edit "z_001"
         fgt-001 (z_001)  set interface "port8" "port9" "port10"
         fgt-001 (z_001)  next
         fgt-001 (zone)  end


         ---> generating verification report
         <--- done generating verification report


         install finished

      .. note::

         The response is returned as plain text (``Content-Type: html``), not
         as JSON.

Some URLs caught in #0659916
++++++++++++++++++++++++++++

.. code-block:: text

   Fri 2020-10-23 10:11:38.788 ======== PARAMETERS THAT ARE BEING USED ========
   Fri 2020-10-23 10:11:38.788 test type = json
   Fri 2020-10-23 10:11:38.788 user = qa12
   Fri 2020-10-23 10:11:38.788 password = **********
   Fri 2020-10-23 10:11:38.788 json_url = https://10.2.88.20/jsonrpc
   Fri 2020-10-23 10:11:38.788 json_web_proxy = 2
   Fri 2020-10-23 10:11:38.789 json_web_login_urls = ['https://10.2.88.20/cgi-bin/module/flatui_auth', 'https://10.2.88.20/p/app/']
   Fri 2020-10-23 10:11:38.789 json_web_logout_url = https://10.2.88.20/cgi-bin/module/frame/logout
   Fri 2020-10-23 10:11:38.789 json_web_url = https://10.2.88.20/cgi-bin/module/flatui/json
   Fri 2020-10-23 10:11:38.789 json_web_fast_url = https://10.2.88.20/cgi-bin/module/forward
   Fri 2020-10-23 10:11:38.789 rest_file_content = False

How to perform a device revision diff?
++++++++++++++++++++++++++++++++++++++

The following example shows how to generate a diff for the device with
ID `184` and its revisions `123` and `124`:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "get",
           "url": "/gui/adom/dvm/device/revision/diff",
           "params": {
             "deviceId": "184",
             "from": 123,
             "to": 124,
             "options": 0
           }
         }

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": {
                 "patch": [ "..." ],
                 "version1": "#config-version=FGVMK6-7...",
                 "version2": "#config-version=FGVMK6-7..."
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/adom/dvm/device/revision/diff"
             }
           ]
         }

      .. note::

         - The ``patch`` array contains the diff between the two device
           revisions.
         - The ``version1`` and ``version2`` fields contain the full
           configuration of the two revisions.

How to get the factory default config of a managed device?
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

The following example shows how to get the factory default configuration of
the managed device ``dut_fgt1``:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "get_download",
           "url": "/gui/adom/dvm/device/revision/content",
           "params": {
             "deviceId": "201",
             "deviceName": "dut_fgt1",
             "rev": 0,
             "sn": "FGVMULREDACTED77",
             "options": 3,
             "user": "admin",
             "password": ""
           }
         }

   .. tab-item:: RESPONSE

      .. code-block:: text

         #config-version=FGVMK6-6.00-FW-build1803-000000:opmode=0:vdom=0:user=admin
         #version=600
         #build=1803
         #branch_pt=1803
         #platform=FORTIGATE-VM64-KVM
         #serialno=FGVMULREDACTED77
         #logdisk=1
         #mgmt.data=00000000000000000000,00000000000000000000,00000000000000000000,00000000000000000000
         #mgmt.dat2=00000000000000000000,00000000000000000000,00000000000000000000,00000000000000000000

         config system global
         set alias "FortiGate-VM64-KVM"
         set hostname "FortiGate-VM64-KVM"
         set timezone 04
         end
         config system accprofile
         edit "prof_admin"
         set secfabgrp read-write
         set ftviewgrp read-write
         set authgrp read-write
         set sysgrp read-write
         set netgrp read-write

How to operate the policy package check operation?
++++++++++++++++++++++++++++++++++++++++++++++++++

1. Trigger the policy package check operation

   .. tab-set::

      .. tab-item:: REQUEST

         .. code-block:: text

            POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
            Content-Type: application/json
            Xsrf-Token: <csrf_token>

            {
              "method": "create",
              "url": "/gui/adoms/157/pkgs/7494/consistency-checker"
            }

         .. note::

            ``157`` and ``7494`` are the ADOM and Policy Package OIDs
            respectively.

      .. tab-item:: RESPONSE

         .. code-block:: json

            {
              "result": [
                {
                  "data": {
                    "taskId": 365
                  },
                  "id": null,
                  "status": {
                    "code": 0,
                    "message": ""
                  },
                  "url": "/gui/adoms/157/pkgs/7494/consistency-checker"
                }
              ]
            }

         It is required to wait for task completion.

2. Get the Policy Package check result

   .. tab-set::

      .. tab-item:: REQUEST

         .. code-block:: text

            POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
            Content-Type: application/json
            Xsrf-Token: <csrf_token>

            {
              "method": "get",
              "url": "/gui/adoms/157/pkgs/7494/consistency-checker"
            }

         .. note::

            ``157`` and ``7494`` are the ADOM and Policy Package OIDs
            respectively.

      .. tab-item:: RESPONSE

         .. code-block:: json

            {
              "result": [
                {
                  "data": {
                    "status": "ok",
                    "timestamp": "Mon Apr 19 10:14:35 2021",
                    "type": 1,
                    "name": "demo",
                    "pkgname": "ppkg_buggy",
                    "rec": [
                      {
                        "type": 3,
                        "name": "4",
                        "full_shadow_count": "3",
                        "partial_shadow_count": "8",
                        "none policy count": "0",
                        "none_rec": [],
                        "rec": [
                          "[REPORT HERE]"
                        ]
                      }
                    ]
                  },
                  "id": null,
                  "status": {
                    "code": 0,
                    "message": ""
                  },
                  "url": "/gui/adoms/157/pkgs/7494/consistency-checker"
                }
              ]
            }

         In fact this request will alway return the latest Policy Package check
         report.

How to operate a policy package diff operation?
+++++++++++++++++++++++++++++++++++++++++++++++

1. Trigger the policy package diff operation

   .. tab-set::

      .. tab-item:: REQUEST

         .. code-block:: text

            POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
            Content-Type: application/json
            Xsrf-Token: <csrf_token>

            {
              "method": "processPreview",
              "url": "/gui/adom/installation/pkg/install",
              "params": {
                "pkgOid": 3292,
                "installDevIds": "170-0"
              }
            }

         .. note::

            ``pkgOid`` and ``installDevIds`` are the policy package and
            managed device OIDs. For the managed device, ``170-0`` refers to
            device OID and VDOM OID.

      .. tab-item:: RESPONSE

         .. code-block:: json

            {
              "result": [
                {
                  "data": {
                    "isSchd": 0,
                    "msg": "",
                    "result": "ok",
                    "tid": 369
                  },
                  "id": null,
                  "status": {
                    "code": 0,
                    "message": ""
                  },
                  "url": "/gui/adom/installation/pkg/install"
                }
              ]
            }

         When we look in task monitor in FortiManager GUI, this action trigger
         a *copy* operation.

         When the task is complete we have to trigger an install preview
         operation.

2. Trigger an install preview operation

   Here we could use the normal FortiManager JSON RPC API, but we have to
   remain in the same session. This is why we're using the flatui_proxy to
   trigger the install preview operation.

How to CSV export components from policy package?
+++++++++++++++++++++++++++++++++++++++++++++++++

By components we mean:

- Firewall policies
- Global header/footer policies
- Shaping policies
- etc.

It's a two steps process:

1. First we need to trigger the export task, mentioning what do we want to CSV
   export
2. Then we need to download the resulting file.

Trigger the CSV export task
___________________________

The following example shows how to trigger the CSV export of the firewall
policies:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "create",
           "url": "/gui/adoms/157/pkgs/3292/file-csv",
           "params": {
             "content": [
               {
                 "cateId": 181,
                 "fields": [
                   "policyid",
                   "action",
                   "name"
                 ]
               }
             ]
           }
         }

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": {
                 "taskid": "a287fb14-0b18-11ec-ae55-02090f000116"
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/adoms/157/pkgs/3292/file-csv"
             }
           ]
         }

Let's have a look at the ``content`` attribute.

- ``cateId`` is the type of the policy we want to export. In this example
  ``181`` is for the ``firewall policy``.

  * Should you want to export ``global header policy`` or ``global footer
    policy`` you will have to use ``1474`` or ``1476`` respectively.

  * For ``firewall shaping-policy`` or ``firewall proxy-policy`` you will have
    to use ``1640`` or ``1844`` respectively.

  * All of those ID could be obtain by using the commands:

    .. code-block:: text

       execute fmpolicy print-adom-object <adom> ?
       execute fmpolicy print-adom-package <adom> 1 <package> ?

- It is possible to ask for multiple policy types in a single request:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "create",
           "url": "/gui/adoms/157/pkgs/3292/file-csv",
           "params": {
             "content": [
               {
                 "cateId": 181,
                 "fields": [
                   "policyid",
                   "action",
                   "name"
                 ]
               }
               {
                 "cateId": 1474,
                 "fields": [
                   "policyid",
                   "action",
                   "name",
                   "comments",
                   "srcaddr"
                 ]
               },
                 "cateId": 1476,
                 "fields": [
                   "policyid",
                   "action",
                   "name",
                   "dstaddr"
                 ]
               }
             ]
           }
         }

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": {
                 "taskid": "a287fb14-0b18-11ec-ae55-02090f000116"
               },
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/adoms/157/pkgs/3292/file-csv"
             }
           ]
         }

As you can see, we can also be very specific when it comes to declare the fields
we want to be exported in the CSV output. And the other important information,
is that the order of the exported fields will be respected.

For instance, in
the above request, the FortiManager will export the fields ``policyid``, ``action``,
``name`` and ``dstaddr``, in that order, for ``global footer policy`` (i.e.,
``1476``).

Obviously, values ``157`` and ``3293`` are the ADOM and Policy Package OID
respectively.

Download the CSV file
_____________________

The following example shows how to download the resulting CSV file:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         GET https://<fmg_ip>/flatui/api/gui/download?filepath=policypackage-3292.csv&downloadname=ppkg_branches-20210901-120531.csv
         Xsrf-Token: <csrf_token>

      An equivalent ``curl`` command:

      .. code-block:: shell

         curl -s -k -b cookie.jar \
           -H "Xsrf-Token: ${csrf_token}" \
           -o ppkg_branches-20210901-120531.csv \
           "https://${fmg_ip}/flatui/api/gui/download?filepath=policypackage-3292.csv&downloadname=ppkg_branches-20210901-120531.csv"

      .. note::

         The attribute ``downloadname`` is optional; if ommited, the CSV file
         name will be from the value of the ``filepath`` attribute.

   .. tab-item:: RESPONSE

      .. code-block:: text

         policyid,action,name,scope
         "1","accept","ul_egress_traffic","[All Devices/Groups]"
         "2","accept","ol_ingress_traffic","[All Devices/Groups]"
         "3","accept","ol_egress_traffic","[All Devices/Groups]"
         "10001","accept","policy_0001","[All Devices/Groups]"
         "10002","accept","policy_0002","[All Devices/Groups]"
         "10003","accept","policy_0003","[All Devices/Groups]"
         "11001","deny","","[All Devices/Groups]"
         "10004","accept","policy_0004","[All Devices/Groups]"
         "10005","accept","policy_0005","[All Devices/Groups]"
         "10006","accept","policy_0006","[All Devices/Groups]"
         "10007","accept","policy_0007","[All Devices/Groups]"
         "10008","accept","policy_0008","[All Devices/Groups]"
         [...]

How to download exported templates file?
++++++++++++++++++++++++++++++++++++++++

See section :ref:`How to export a selected list of templates?` for more details
about exporting FortiManager Provisioning Templates using the FortiManager API.

The following example shows how to download the exported templates file
``export_template_-FMG-VMTM24012156-BCBLjl.json`` produced by task ``952``:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         GET https://<fmg_ip>/flatui/api/gui/deploy/export?filename=export_template_-FMG-VMTM24012156-BCBLjl.json&downloadname=952_export_template_-FMG-VMTM24012156-BCBLjl.json
         Xsrf-Token: <csrf_token>

      An equivalent ``curl`` command:

      .. code-block:: shell

         filename=export_template_-FMG-VMTM24012156-BCBLjl.json
         taskid=952

         curl -s -k -b cookie.jar \
           -H "Xsrf-Token: ${csrf_token}" \
           -o ${filename} \
           "https://${fmg_ip}/flatui/api/gui/deploy/export?filename=${filename}&downloadname=${taskid}_${filename}"

How to download a FortiManager packet capture?
++++++++++++++++++++++++++++++++++++++++++++++

See section :ref:`FortiManager Packet capture` for more details about operating
FortiManager packet captures using the FortiManager API.

The following example shows how to download the existing FortiManager packet
capture file ``sniffer_port1.1.pcap``:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         GET https://<fmg_ip>/flatui/api/gui/sniff/export?filename=sniffer_port1.1.pcap&downloadname=sniffer_port1.1.pcap
         Xsrf-Token: <csrf_token>

      An equivalent ``curl`` command:

      .. code-block:: shell

         curl -s -k -b cookie.jar \
           -H "Xsrf-Token: ${csrf_token}" \
           -o sniffer_port1.1.pcap \
           "https://${fmg_ip}/flatui/api/gui/sniff/export?filename=sniffer_port1.1.pcap&downloadname=sniffer_port1.1.pcap"

How to get the list of vulnerabilities for your managed devices?
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

This is to get the list of vulnerabilities as shown in the following screenshot
from FortiManager 7.4.5:

.. thumbnail:: images/alternative_fortimanager_api/image_001.png

The following example shows how to get the list of vulnerabilities for the
managed devices in the ADOM ``root``:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "get",
           "url": "/gui/adoms/3/dvm/psirt"
         }

      .. note::

         ``3`` is the OID of the ADOM ``root``.

   .. tab-item:: RESPONSE

      .. literalinclude:: datas/alternative_fortimanager_api/output_001.json
         :language: json

You can consider reading section :ref:`How to get Fortinet vulnerabilities for
your managed devices?` to get the list of vulnerabilities for your managed
devices using a more regular way.

How to partial install an IPS profile to all concerned targets?
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Goal is to avoid specifying the list of targets (devices and VDOMs) to which the
IPS profile has to be installed. This is really useful when you have a large
number of targets and you don't want to specify them one by one in the API
request.

Unfortunately, this is not possible with the FortiManager JSON RPC API, but it
is possible with the FortiManager GUI API at the price of an extra API call to
get the list of targets.

The following example shows how to partial install an IPS profile named
``ips_profile_001`` to all concerned targets:

#. First, you need to get the list of targets for the IPS profile:

   .. tab-set::

      .. tab-item:: REQUEST

         .. code-block:: text

            POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
            Content-Type: application/json
            Xsrf-Token: <csrf_token>

            {
              "method": "get",
              "url": "/gui/installation/adoms/170/objects",
              "params": {
                "objects": [
                  {
                    "cate": 288,
                    "key": "ips_sensor_001"
                  }
                ]
              }
            }

         .. note::

            - ``170`` is the OID of the ADOM to which the IPS profile belongs.
              You can't use the symbolic ADOM name.
            - ``288`` is the category ID for IPS profiles. You can get it by
              using the command ``execute fmpolicy print-adom-object <adom> ?``.

      .. tab-item:: RESPONSE

         .. code-block:: json

            {
              "result": [
                {
                  "data": [
                    {
                      "oid": 1074,
                      "vdom": 3
                    },
                    {
                      "oid": 1086,
                      "vdom": 3
                    },
                    {
                      "oid": 1062,
                      "vdom": 3
                    }
                  ],
                  "id": null,
                  "status": {
                    "code": 0,
                    "message": ""
                  },
                  "url": "/gui/installation/adoms/170/objects"
                }
              ]
            }

         .. note::

            The list of targets is in the ``data`` block of the response. Each
            target is represented by a device OID and a VDOM OID.

#. Second, you can trigger the partial install operation for the IPS profile
   specifying the list of targets in the API request:

   .. tab-set::

      .. tab-item:: REQUEST

         .. code-block:: text

            POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
            Content-Type: application/json
            Xsrf-Token: <csrf_token>

            {
              "method": "post",
              "url": "/gui/installation/adoms/170/objects",
              "params": {
                "objects": [
                  {
                    "cate": 288,
                    "key": "ips_sensor_001"
                  }
                ],
                "scope": [
                  {
                    "oid": 1074,
                    "vdom": 3
                  },
                  {
                    "oid": 1086,
                    "vdom": 3
                  },
                  {
                    "oid": 1062,
                    "vdom": 3
                  }
                ],
                "comment": ""
              }
            }

         .. note::

            The list of targets is specified in the ``scope`` block of the
            request. Each target is represented by a device OID and a VDOM
            OID. However, you could have used symbolic names instead of OIDs:

            .. code-block:: json

               "scope": [
                 {
                   "name": "dev_001",
                   "vdom": "root"
                 },
                 {
                   "name": "dev_002",
                   "vdom": "root"
                 },
                 {
                   "name": "dev_003",
                   "vdom": "root"
                 }
               ]

      .. tab-item:: RESPONSE

         .. code-block:: json

            {
              "result": [
                {
                  "data": {
                    "taskId": 599
                  },
                  "id": null,
                  "status": {
                    "code": 0,
                    "message": ""
                  },
                  "url": "/gui/installation/adoms/170/objects"
                }
              ]
            }

         .. note::

            The response contains the task ID of the partial install operation.
            You can use it to track the task completion.

How to operate the Feature Visibility in Device Manager?
++++++++++++++++++++++++++++++++++++++++++++++++++++++++

This is to enable/disable the menu items exposed in the FortiManager GUI Device
Manager, for a given ADOM.

The following example shows how to set the Feature Visibility for the ``root``
ADOM with OID ``3``:

.. tab-set::

   .. tab-item:: REQUEST

      .. code-block:: text

         POST https://<fmg_ip>/cgi-bin/module/flatui_proxy
         Content-Type: application/json
         Xsrf-Token: <csrf_token>

         {
           "method": "update",
           "url": "/gui/adoms/3/customize",
           "params": {
             "dvmCustomize": {
               "dvmConfigDisplayOpts": [
                 "dashboard",
                 "interface",
                 "dns",
                 "ipam",
                 "staticroute_all",
                 "webfltroverride",
                 "phase1_all",
                 "phase2_all",
                 "aggregate",
                 "manualkey_all",
                 "concentrator",
                 "vpnsettings",
                 "cfgvdom",
                 "glbresourcetbl",
                 "administrator",
                 "adminprof",
                 "adminsettings",
                 "snmp",
                 "replacemsg",
                 "replacemsggrp",
                 "fortiguard",
                 "vpncacert",
                 "modem",
                 "localhostid",
                 "alertemailsett",
                 "csf",
                 "automation_stitch",
                 "automation_trigger",
                 "automation_action",
                 "fortisandbox",
                 "logsettings",
                 "threatweight",
                 "clionlyid"
               ],
               "ptDisplayOpts": [
                 "dvm_pt_tmplgrp",
                 "dvm_pt_ipsectmpl",
                 "dvm_pt_bgptmpl",
                 "dvm_pt_sdwantmpl",
                 "dvm_pt_overlaytmpl",
                 "dvm_pt_systmpl",
                 "dvm_pt_routetmpl",
                 "dvm_pt_apptmpl",
                 "dvm_pt_clitmpl",
                 "dvm_pt_fbauth",
                 "dvm_pt_certprof",
                 "dvm_pt_crprof"
               ]
             }
           }
         }

      .. note::

         - ``3`` is the OID of the target ADOM.

         - ``dvmConfigDisplayOpts`` lists the menu items to expose under the
           Device Manager configuration tree (e.g. ``dashboard``,
           ``interface``, ``dns``, ``administrator``, ``fortiguard``, etc.).
           Remove an entry from the array to hide the corresponding menu
           item; keep (or add back) an entry to expose it.

         - ``ptDisplayOpts`` lists the Provisioning Template types to expose
           (e.g. ``dvm_pt_tmplgrp``, ``dvm_pt_ipsectmpl``,
           ``dvm_pt_certprof``, etc.), following the same enable/disable
           logic.

      An equivalent ``curl`` command, where ``payload.json`` contains the JSON
      body above:

      .. code-block:: shell

         curl -s -k -b cookie.jar \
           -H "Content-Type: application/json" \
           -H "Xsrf-Token: ${csrf_token}" \
           https://${fmg_ip}/cgi-bin/module/flatui_proxy \
           -d @payload.json | jq

   .. tab-item:: RESPONSE

      .. code-block:: json

         {
           "result": [
             {
               "data": null,
               "id": null,
               "status": {
                 "code": 0,
                 "message": ""
               },
               "url": "/gui/adoms/3/customize"
             }
           ]
         }

How to operate the Feature Visibility in Provioning Template?
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

See {ref}`How to operate the Feature Visibility in Device Manager?` for more
details.

REST API
--------

Yes you can use REST API! (#0872278)

.. note::

   When the URL request carries a non-empty path (for
   instance ``/jsonrpc/sys/status``), then the HTTP handler enters REST mode.
   In this mode, and if no valid session cookie is present, the handler
   attempts HTTP-Basic authentication instead of the JSON-RPC login flow.
   This is what enables the ``curl -u user:password https://<fmg_ip>/jsonrpc/...``
   form used in this section. Starting with 7.2.14, 7.4.14, 7.6.10 and 8.0.4 (#1335638),
   this path honors the ``admin-lockout-threshold``/``admin-lockout-duration``
   settings and emits login-failure events.

Most |fmg_api| requests have a REST counterpart.

For instance:

+----------------------------------------------+--------------------------------------------------------------------+
|FortiManager JSON RPC ``url``                 |HTTP URL                                                            |
+==============================================+====================================================================+
|``/dvmdb/adom``                               |``https://<fmg_ip>/jsonrpc/dvmdb/adom``                             |
+----------------------------------------------+--------------------------------------------------------------------+
|``/pm/config/adom/root/obj/firewall/address/``|``https://<fmg_ip>/jsonrpc/pm/config/adom/roo/obj/firewall/address``|
+----------------------------------------------+--------------------------------------------------------------------+

JSON RPC methods are mapped to HTTP methods:

+---------------+-----------+
|JSON RPC method|HTTP method|
+===============+===========+  
|``get``        |``GET``    |
+---------------+-----------+
|``put``        |``PUT``    |
+---------------+-----------+
|``exec``       |``POST``   |
+---------------+-----------+
|``update``     |``UPDATE`` |
+---------------+-----------+
|``delete``     |``DELETE`` |
+---------------+-----------+

The ``data`` block used by some |fmg_api| requests should be part of the HTTP
query string!

If the |fmg_api|  cannot be converted with the above instructions, then it's
simply not supported for REST API.

REST API only supports HTTP basic authentication; you can use same credentias as
with the |fmg_api|. It doesn't support token-based authentication; you can't use
a ``Authorization`` header to pass a bearer token.

Getting system status
+++++++++++++++++++++

**REQUEST:**

.. code-block:: shell

   curl -s -k -u devops:fortinet https://10.210.35.112/jsonrpc/sys/status | jq

**RESPONSE:**

.. code-block:: json

   {
     "result": [
       {
         "data": {
           "Admin Domain Configuration": "Enabled",
           "BIOS version": "04000002",
           "Branch Point": "1317",
           "Build": "1317",
           "Current Time": "Mon Jan 09 22:51:15 CET 2023",
           "Daylight Time Saving": "Yes",
           "FIPS Mode": "Disabled",
           "HA Mode": "Stand Alone",
           "Hostname": "prod-fmg-722-interim-001",
           "License Status": "Valid",
           "Major": 7,
           "Max Number of Admin Domains": 105,
           "Max Number of Device Groups": 100,
           "Minor": 2,
           "Offline Mode": "Disabled",
           "Patch": 2,
           "Platform Full Name": "FortiManager-VM64-KVM",
           "Platform Type": "FMG-VM64-KVM",
           "Release Version Information": " (Interim)",
           "Serial Number": "FMVMELTM22000017",
           "TZ": "Europe/Brussels",
           "Time Zone": "(GMT+1:00) Brussels, Copenhagen, Madrid, Paris.",
           "Version": "v7.2.2-build1317 230107 (Interim)",
           "x86-64 Applications": "Yes"
         },
         "status": {
           "code": 0,
           "message": "OK"
         },
         "url": "/sys/status"
       }
     ]
   }

Get list of ADOMs
+++++++++++++++++

**REQUEST:**

.. code-block:: shell

   curl -s -k -u devops:fortinet https://10.210.35.112/jsonrpc/dvmdb/adom/root | jq
   

**RESPONSE:**

.. code-block:: json

   {
     "result": [
       {
         "data": {
           "create_time": 0,
           "desc": "",
           "flags": 136,
           "log_db_retention_hours": 1440,
           "log_disk_quota": 51200,
           "log_disk_quota_alert_thres": 90,
           "log_disk_quota_split_ratio": 70,
           "log_file_retention_hours": 8760,
           "logview_customize": "",
           "mig_mr": 0,
           "mig_os_ver": 0,
           "mode": 1,
           "mr": 2,
           "name": "root",
           "obj_customize": "",
           "oid": 3,
           "os_ver": 7,
           "restricted_prds": 1,
           "state": 1,
           "tab_status": "",
           "uuid": "14d92a26-8dd6-51ed-b0ed-8258bafad045",
           "workspace_mode": 1
         },
         "status": {
           "code": 0,
           "message": "OK"
         },
         "url": "/dvmdb/adom/root"
       }
     ]
   }

Using FortiManager GUI
----------------------

Caught in #273964.

It seems to be available only with the new FortiManager flat UI (FortiManager 5.0.0).

We have to use this special HTTP URL:

.. code-block::

   https://FMG_IP/cgi-bin/module/flatui/json?req={<your JSON request>}

For instance, to get firewall policy ID 2 from Policy Package ``default`` located in ADOM ``ADOM_54_001``:

**REQUEST:**

.. code-block::

   https://192.168.194.62/cgi-bin/module/flatui/json?req={'id':2,'method':'get', 'params':[{'url':'pm/config/adom/ADOM_54_001/pkg/default/firewall/policy/2', 'data':{}}]}

**RESPONSE:**

.. code-block:: json

		{ "code": 0, "message": "", "data": { "id": 2, "result": [ { "data": { "_byte": 789, "_first_hit": 1443701598, "_global-dst-intf": "", "_global-src-intf": "", "_global-vpn-tgt": 0, "_hitcount": 377, "_last_hit": 1444003543, "_pkts": 55, "action": 1, "auth-path": 0, "auth-redirect-addr": "", "auto-asic-offload": 1, "block-notification": 0, "captive-portal-exempt": 0, "capture-packet": 0, "comments": "", "diffserv-forward": 0, "diffserv-reverse": 0, "diffservcode-forward": "000000", "diffservcode-rev": "000000", "disclaimer": 0, "dsri": 0, "dstaddr": [ "HOST_102" ], "dstaddr-negate": 0, "dstintf": [ "OUT" ], "firewall-session-dirty": 0, "fixedport": 0, "fsso": 0, "global-label": "Project #1", "inbound": 0, "ippool": 0, "label": "Project #1", "logtraffic": 2, "logtraffic-start": 0, "match-vip": 0, "name": "Policy_002", "nat": 0, "natinbound": 0, "natip": [ "0.0.0.0", "0.0.0.0" ], "natoutbound": 0, "ntlm": 0, "ntlm-guest": 0, "obj seq": 2, "outbound": 0, "permit-any-host": 0, "permit-stun-host": 0, "policyid": 2, "profile-type": 0, "redirect-url": "", "rsso": 0, "rtp-nat": 0, "scan-botnet-connections": 0, "schedule": [ "always" ], "schedule-timeout": 0, "send-deny-packet": 0, "service": [ "ALL" ], "service-negate": 0, "session-ttl": 0, "srcaddr": [ "HOST_002" ], "srcaddr-negate": 0, "srcintf": [ "IN" ], "ssl-mirror": 0, "status": 1, "tcp-mss-receiver": 0, "tcp-mss-sender": 0, "timeout-send-rst": 0, "utm-status": 0, "uuid": "d9a9999e-ad46-51e5-9f9a-e454832135f0", "vlan-cos-fwd": 255, "vlan-cos-rev": 255, "wanopt": 0, "wanopt-detection": 1, "wanopt-passive-opt": 0, "wccp": 0, "webcache": 0, "webcache-https": 0, "wsso": 1 }, "status": { "code": 0, "message": "OK" }, "url": "pm\/config\/adom\/ADOM_54_001\/pkg\/default\/firewall\/policy\/2" } ] } }
		

Using *requests* python module
------------------------------

Caught in #600130.

The advantage is that we don't have to:

- Authenticate
- Provide a session ID

1. Enter the FortiManager shell and launch python
   
.. code-block:: shell

		fmg # execute shell
		# python

2. Enter the following python excerpt

.. code-block:: python

		>>> python
		>>> import requests
		>>> url = "http://localhost/jsonrpc"
		>>> data = {
		... "id": 1,
		... "method": "get",
		... "params": [
		... {
		... "url": "/pm/config/device/FGTv2/vdom/root/system/dhcp/server"
		... }
		... ]
		... }
		{'id': 1, 'method': 'get', 'params': [{'url':
		'/pm/config/device/FGTv2/vdom/root/system/dhcp/server'}]}
		>>> r = requests.post(url, json=data)
		>>> r.json()

Using *ServiceProxy* python module
----------------------------------

Caught in #602275.

1. Enter the FortiManager shell and launch python
   
.. code-block:: shell

		fmg # execute shell
		# python

2. Enter the following python excerpt

.. code-block:: python

		>>> from jsonrpc.proxy import ServiceProxy
		>>> s=ServiceProxy("http://localhost/jsonrpc")
		>>> p={"url": "dvmdb/adom/INTERNET_FW", "data":{"flags":17821}}
		>>> ret=s.set(p)


.. note::

   It doesn't work anymore since FortiManager is using python 3.7.x
