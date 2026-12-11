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
    <entry key="caLocation0" class="class java.lang.String">cert/truststore-root.p12</entry>
    <entry key="caPassword0" class="class java.lang.String">…</entry>
    <entry key="enrollForCertificateWithTrust0" class="class java.lang.Boolean">true</entry>
  </preference>
</preferences>
```

## Enrollment URI and QR code
`tak://com.atakmap.app/enroll?host=<host>&username=<u>&token=<t>`

## Transfer
- Upload with `PUT /Marti/sync/missionupload`. Announce it with a CoT `b-f-t-r` whose `<fileshare>` detail carries the hash, size and sender URL.
- Recipients download with `GET /Marti/sync/content?hash=`. The hash is the SHA-256 of the zip, in lowercase hex.
