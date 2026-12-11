# Standard: Data Packages

## Layout
A data package is a zip archive:
```
MANIFEST/manifest.xml
<uid-dir>/<files…>
```
```xml
<MissionPackageManifest version="2">
  <Configuration>
    <Parameter name="uid" value="<uuid>"/>
    <Parameter name="name" value="<display name>"/>
    <Parameter name="onReceiveDelete" value="true"/>
  </Configuration>
  <Contents>
    <Content ignore="false" zipEntry="certs/config.pref"/>
    <Content ignore="false" zipEntry="certs/truststore-root.p12"/>
  </Contents>
</MissionPackageManifest>
```

## Connection package (`.pref`)
```xml
<preferences>
  <preference version="1" name="cot_streams">
    <entry key="count" class="class java.lang.Integer">1</entry>
    <entry key="description0" class="class java.lang.String">otak</entry>
    <entry key="enabled0" class="class java.lang.Boolean">true</entry>
    <entry key="connectString0" class="class java.lang.String">host:8089:ssl</entry>
    <entry key="enrollForCertificateWithTrust0" class="class java.lang.Boolean">true</entry>
  </preference>
  <preference version="1" name="com.atakmap.app_preferences">
    <entry key="caLocation" class="class java.lang.String">cert/truststore-root.p12</entry>
    <entry key="caPassword" class="class java.lang.String">…</entry>
    <entry key="certificateLocation" class="class java.lang.String">cert/client.p12</entry>
    <entry key="clientPassword" class="class java.lang.String">…</entry>
  </preference>
</preferences>
```

The `cot_streams` keys and the un-suffixed `caLocation`, `caPassword`, `clientPassword` and `certificateLocation` keys in `com.atakmap.app_preferences` match a real tak.gov iTAK `.pref`. `enrollForCertificateWithTrust0` is not in that file and is still *unverified*.

## Enrollment URI and QR code
`tak://com.atakmap.app/enroll?host=<host>&username=<u>&token=<t>`

## Transfer
- Upload with **`POST /Marti/sync/missionupload?hash=&filename=&creatorUid=`**, multipart form field **`assetfile`**. TAK Server rejects PUT. The response body is the download URL. Announce it with a CoT `b-f-t-r` whose `<fileshare>` detail carries the hash, size and sender URL.
- Recipients download with `GET /Marti/sync/content?hash=`. The hash is the SHA-256 of the zip, in lowercase hex.
