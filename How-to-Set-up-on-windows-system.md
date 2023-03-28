Welcome to the document-management-system wiki!

# How to add source code from git
turn on terminal, and move your workspace.(for example: d:\workspace)
```sh
D:
cd workspace
git clone https://github.com/isos-consulting/document-management-system.git
```

## Intellij CE
- Click Open Project Button
- Select document-management-system from file-explorer

![image](https://user-images.githubusercontent.com/49608580/228153935-9df7a457-9d8f-46f3-9176-34ed7e487470.png)

- Select SDK(recommand jdk 1.8)

![image](https://user-images.githubusercontent.com/49608580/228155229-f0562d5c-a29e-44c4-8407-eed73e998a42.png)
![image](https://user-images.githubusercontent.com/49608580/228155287-6b87daf0-ce5e-4a6a-9449-966569878585.png)
![image](https://user-images.githubusercontent.com/49608580/228155332-129fbe0f-8ad4-464f-9a59-5e92f1d80198.png)

- add run/debug configure
- select maven
- add execute commnad `package -DskipTests`

![image](https://user-images.githubusercontent.com/49608580/228156004-b36fa72d-eb8a-46ef-ab4b-2880a8664992.png)
![image](https://user-images.githubusercontent.com/49608580/228156120-f860c7b9-5042-4578-b930-0d37ec8b037c.png)

- select openkm from run configuration select list

![image](https://user-images.githubusercontent.com/49608580/228156990-4cb1305d-e2c5-42bc-a602-972bd2c4ffe0.png)

- confirm build results

![image](https://user-images.githubusercontent.com/49608580/228157791-5c8c8316-83bb-4129-84d6-cde721d159e4.png)

