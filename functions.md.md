# CRUD
## 1. Create

- int addPerson(Person p[],int count);
- 사람이름, 부서, 출근시간, 퇴근시간을 등록한다.

<img width="222" alt="create" src="https://user-images.githubusercontent.com/79921084/167649771-e847b4b3-590d-44b9-898e-6b5c9cfa8283.png">


## 2. Read

- void listPerson(Person p[],int count);
- 등록된 정보를 순서대로 나열한다.

<img width="287" alt="read" src="https://user-images.githubusercontent.com/79921084/167650052-1858f535-d076-49f5-b084-03a2285bc3cb.png">


## 3. Update

- int updatePerson(Person p[]);
- 등록된 정보 중 번호를 골라 수정한다.

<img width="339" alt="update" src="https://user-images.githubusercontent.com/79921084/167650331-c5d8a044-7129-4b8d-86b4-dde5531be634.png">


## 4. Delete

- int deletePerson(Person p[],int num);
- 등록된 정보 중 번호를 골라 삭제한다.

<img width="336" alt="delete" src="https://user-images.githubusercontent.com/79921084/167650773-a865e085-89e3-426d-b889-152eaa914e99.png">

# 검색기능
## 1. 출근시간 검색 (검색 기능1)

- 입력한 출근시간이 등록한 정보와 일치하는 사용자를 찾고 나열한다.

<img width="345" alt="search 1" src="https://user-images.githubusercontent.com/79921084/167648602-a5d00842-7258-466b-939b-ccfec4c49163.png">

## 2. 퇴근시간 검색 (검색 기능2)

- 입력한 퇴근시간이 등록한 정보와 일치하는 사용자를 찾고 나열한다.

![select2_퇴근시간](https://user-images.githubusercontent.com/100747281/168480856-27d19c91-1c24-4408-84ca-e3d89581a186.png)


## 3. 이름 검색 (검색 기능3)

- 입력한 이름이 등록한 정보와 일치하는 사용자를 찾고 나열한다.

![select3_이름검색](https://user-images.githubusercontent.com/100747281/168480880-82fc0847-1fe6-4f5f-806f-094f24a3ccba.png)


## 4. 부서 검색(검색 기능4)

- 입력한 부서명이 등록한 정보와 일치하는 사용자를 찾고 나열한다.

![select4_부서검색](https://user-images.githubusercontent.com/100747281/168480917-e34468e9-108b-47cb-8fa2-6d0a400c13e7.png)


# 저장 & 불러오기 기능
## 1. save

- 현재 조회되는 값들을 txt 파일로 저장한다.

![savedata](https://user-images.githubusercontent.com/100747281/168480938-4e56c2c0-34ad-4cea-a008-28507e0f4df0.png)


## 2. load

- 저장된 txt 파일을 불러온다.

![load](https://user-images.githubusercontent.com/100747281/168480952-59622985-fdf0-4022-bbbb-bad05e2a2218.png)


# 메뉴 선택 기능

- 어떤 일을 수행할 것인지 선택한다.

<img width="218" alt="select" src="https://user-images.githubusercontent.com/79921084/167651416-d8d21b0b-4c4f-44f4-8296-a481f182481d.png">
