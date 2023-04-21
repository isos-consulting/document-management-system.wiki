# How to regist metadatagroup
1. Administration 탭을 선택합니다

![image](https://user-images.githubusercontent.com/49608580/233517960-4478070a-640d-4bfb-89cd-68d8ada39549.png)

2. MetaData 아이콘을 클릭합니다
3. Edit metadata groups 탭을 선택합니다

![image](https://user-images.githubusercontent.com/49608580/233517993-8e749c5a-eb0f-4d19-b452-e6dfc1d2528e.png)


4. 편집창에 [문서 보존연한 필드 설정(XML)](#how-to-configure-retention-period-field(XML))을 참고하여 정보를 추가합니다
5. Edit 버튼을 클릭합니다

![image](https://user-images.githubusercontent.com/49608580/233518018-cdf4472a-bca1-40e8-84a3-95ecfd3b650d.png)

6. Register metadata groups 버튼을 클릭합니다

![image](https://user-images.githubusercontent.com/49608580/233518032-7130ee07-745e-447a-ac45-08df838001a8.png)

# How to configure retention period field(XML)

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

