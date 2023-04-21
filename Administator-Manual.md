# How to regist metadatagroup
1. Administration 탭을 선택합니다

![image](https://user-images.githubusercontent.com/49608580/233517960-4478070a-640d-4bfb-89cd-68d8ada39549.png)

2. MetaData 아이콘을 클릭합니다
3. Edit metadata groups 탭을 선택합니다

![image](https://user-images.githubusercontent.com/49608580/233517993-8e749c5a-eb0f-4d19-b452-e6dfc1d2528e.png)


4. 편집창에 [문서 보존연한 필드 설정(XML)](#how-to-configure-retention-period-field)을 참고하여 정보를 추가합니다
5. Edit 버튼을 클릭합니다

![image](https://user-images.githubusercontent.com/49608580/233518018-cdf4472a-bca1-40e8-84a3-95ecfd3b650d.png)

6. Register metadata groups 버튼을 클릭합니다

![image](https://user-images.githubusercontent.com/49608580/233518032-7130ee07-745e-447a-ac45-08df838001a8.png)

# How to configure retention period field

``` XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE property-groups PUBLIC "-//OpenKM//DTD Property Groups 2.0//EN"
                                 "http://www.openkm.com/dtd/property-groups-2.0.dtd">
<property-groups>
<!-- 보존연한 필드는 아래 코드를 추가해주세요 -->
    <property-group label="Management" name="okg:management">
        <select label="Date(Year)" name="okg:management.date" type="simple">
          <option label="1" value="1"/>
          <option label="3" value="3" />
          <option label="5" value="5" />
          <option label="10" value="10" />
          <option label="permanent" value="1000"/>
        </select>
    </property-group>
</property-groups>

```

# How to add retention period field in document table
1. Profiles 아이콘을 클릭합니다
2. Edit 버튼을 클릭합니다

![image](https://user-images.githubusercontent.com/49608580/233519072-beb8e9b1-3050-40c3-885d-3b7766f23076.png)

3. General 탭에서 Wizard > metadata groups에서 Management를 선택합니다

![image](https://user-images.githubusercontent.com/49608580/233519105-abd159c2-3af1-434d-8bae-dffb8ec2c6e0.png)

4. Other 탭을 선택합니다
5. File browser에 Column1에 okg: management.date를 선택합니다
6. Edit 버튼을 클릭합니다

![image](https://user-images.githubusercontent.com/49608580/233519122-aa3a5c76-9294-4e4c-aa75-d135444514a0.png)

# How to register retention period scheduler
1. Crontab 아이콘을 클릭합니다
2. FileExpirationJob이 없다면 3번을 진행합니다
3. New crontab 버튼을 클릭합니다

![image](https://user-images.githubusercontent.com/49608580/233519227-f13d6ba4-1e83-4e78-915d-df5d45d88b38.png)

4. 폼에 아래와 같이 내용을 작성합니다
```
  Name: FileExpirationJob
  Mail: [none@nomail.com](mailto:none@nomail.com)
  Expression: @daily
  Active: ✔
  File: FileExpirationJob.bsh
```
5. FileExpirationJob.bsh 파일이 없다면 [FileExpirationJob.bsh 파일 작성 방법](#fileexpirationjobbsh)을 참고하여 추가합니다
6. Create 버튼을 클릭합니다

![image](https://user-images.githubusercontent.com/49608580/233519287-481a8bfd-f8d4-4a1d-80b8-188c72774b36.png)

# FileExpirationJob.bsh
``` Java
  new com.isos.scheduler.FileExpirationJob().run();
```