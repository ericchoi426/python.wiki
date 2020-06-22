```python
import sys

```

# my_decmps


```python
# # 입력된 문자열의 압축을 해제하는 기능
# @param    inputData   입력데이터 (문자열)
# @return   입력된 문자열의 압축을 해제한 결과 문자열
##########################################
def get_decompressed_string(inputData):

    result = ""

    # 여기서부터 구현 -------------------------> (1)

    last = ""
    for c in inputData:
        if c.isdigit():
            result += last * (int(c) - 1)  # 문자열 곱(반복) 연산, 아래 else에서 기본 1개는 추가되므로 c-1개 만큼 반복
        else:
            result += c
        last = c

    # <----------------------------여기까지 구현 (1)

    return result

```

# my_decmps_run


```python
# -----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 my_decmps.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# -----------------------------------------------
# from decompress.Decompress import *
import sys
sys.my_find_path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    printInput(inputData)
    result = get_decompressed_string(inputData)
    printResult(result)


#########################
# inputData 가져오는 함수
#########################
def loadData():

    ##################
    # 제공 데이터 1
    ##################
    inputData = "a3b4c5"

    ##################
    # 제공 데이터 2
    ##################
    # inputData = "ab4cd3"

    return inputData


###################################
# 출력을 위한 함수들
###################################
def printInput(inputData):
    print('[초기입력데이터]', inputData)


def printResult(result):
    print('[압축해제결과]', result)


#####################################
# 메인 함수 실행
#####################################
if __name__ == '__main__':
    main()

```

    [초기입력데이터] a3b4c5
    [압축해제결과] aaabbbbccccc
    

# my_compute_effort


```python
##########################################
# 휴일 업무 시간을 구하는 기능
# @param    monthWorkInfo   월의 근무 정보
# @return   휴일 업무시간(분)
##########################################
def get_off_day_work(monthWorkInfo):

    offDayWork = 0

    # 여기서부터 구현 -------------------------> (1)
    from datetime import datetime, timedelta

    for dayWorks in monthWorkInfo:
        if dayWorks[1] == "N" and len(dayWorks) > 2:
            for i in range(2, len(dayWorks), 2):
                startTime = datetime.strptime(dayWorks[i], "%H:%M")
                endTime = datetime.strptime(dayWorks[i+1], "%H:%M")
                timeGap = int((endTime - startTime).seconds / 60)
                offDayWork += timeGap

    # <----------------------------여기까지 구현 (1)

    return offDayWork


##########################################
# 해당 월의 인정 M/M을 구하는 기능
# @param    monthWorkInfo   월의 근무 정보
# @return   인정 M/M (소수점 3번째 자리에서 반올림)
##########################################
def get_man_month(monthWorkInfo):

    manMonth = 0

    # 여기서부터 구현 -------------------------> (1)

    from datetime import datetime, timedelta

    manDay = 0
    dayCount = 0

    for dayWorks in monthWorkInfo:
        if dayWorks[1] == "Y":
            dayCount += 1
            workMinute = 0
            if len(dayWorks) > 2:
                for i in range(2, len(dayWorks), 2):
                    startTime = datetime.strptime(dayWorks[i], "%H:%M")
                    endTime = datetime.strptime(dayWorks[i+1], "%H:%M")
                    timeGap = int((endTime - startTime).seconds / 60)
                    workMinute += timeGap

                if workMinute < 4 * 60:
                    manDay += 0
                elif workMinute < 8 * 60:
                    manDay += 0.5
                else:
                    manDay += 1
    # <----------------------------여기까지 구현 (1)

    manMonth = round(manDay / dayCount, 2)

    return manMonth
```

# my_compute_effort_run


```python
# -----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 Effort.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# -----------------------------------------------
#from my_compute_effort.Effort import *
import sys
sys.my_find_path.append("..")


######################
# 메인 함수
######################
def main():
    monthWorkInfo = loadData()

    offDayWork = get_off_day_work(monthWorkInfo)
    printOffDayWork(offDayWork)

    manMonth = get_man_month(monthWorkInfo)
    printManMonth(manMonth)


#########################
# inputData 가져오는 함수
#########################
def loadData():

    ##################
    # 제공 데이터 1
    ##################
    inputData = [
         ["1", "Y", "09:00", "11:00", "11:30", "14:01"],
         ["2", "Y", "08:30", "11:30", "13:00", "16:00", "17:00", "20:00"],
         ["3", "Y", "07:25", "18:00"],
         ["4", "N", "09:29", "11:30", "12:29", "19:30"],
         ["5", "N"],
         ["6", "Y", "09:00", "12:00", "13:00", "18:00"],
         ["7", "Y", "09:00", "12:00", "13:00", "18:00"],
         ["8", "Y", "09:00", "12:00", "13:00", "18:00"],
         ["9", "Y", "09:00", "12:00", "13:00", "15:00"],
         ["10", "Y"],
         ["11", "N"],
         ["12", "N"],
         ["13", "N"],
         ["14", "N"],
         ["15", "N"],
         ["16", "Y"],
         ["17", "Y"],
         ["18", "N"],
         ["19", "N"],
         ["20", "Y", "14:00", "18:00"],
         ["21", "Y", "14:00", "18:00"],
         ["22", "Y", "09:00", "12:00", "13:00", "15:00"],
         ["23", "Y", "09:00", "12:00", "13:00", "18:00"],
         ["24", "Y", "09:00", "12:00", "13:00", "18:00"],
         ["25", "N"],
         ["26", "N"],
         ["27", "Y", "09:00", "12:00", "13:00", "18:00"],
         ["28", "Y", "09:00", "12:00", "13:00", "18:00"],
         ["29", "Y", "09:00", "12:00", "13:00", "18:00"]
    ]

    ##################
    # 제공 데이터 2
    ##################
    # inputData = [
    #     ["1", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["2", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["3", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["4", "N"],
    #     ["5", "N"],
    #     ["6", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["7", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["8", "N"],
    #     ["9", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["10", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["11", "N"],
    #     ["12", "N"],
    #     ["13", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["14", "N"],
    #     ["15", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["16", "N"],
    #     ["17", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["18", "N"],
    #     ["19", "N"],
    #     ["20", "Y", "09:30", "17:30"],
    #     ["21", "Y", "09:30", "17:30"],
    #     ["22", "Y", "09:30", "17:30"],
    #     ["23", "Y", "09:30", "17:30"],
    #     ["24", "Y", "09:30", "17:30"],
    #     ["25", "N", "09:00", "11:00"],
    #     ["26", "N", "09:00", "12:00"],
    #     ["27", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["28", "Y", "09:00", "12:00", "13:00", "18:00"],
    #     ["29", "Y", "09:00", "12:00", "13:00", "18:00"]
    # ]

    return inputData


###################################
# 출력을 위한 함수들
###################################

def printOffDayWork(offDayWork):
    print("[휴일 근로시간]\n {0}분".format(offDayWork))
    print("-" * 40)


def printManMonth(manMonth):
    print("[인정 M/M]\n {0}".format(manMonth))


#####################################
# 메인 함수 실행
#####################################
if __name__ == '__main__':
    main()

```

    [휴일 근로시간]
     542분
    ----------------------------------------
    [인정 M/M]
     0.69
    

# my_find_path


```python
##########################################
# 파일의 개수를 계산하는 기능
# @param    inputData   입력 데이터 (경로 문자열 목록)
# @return   파일의 개수
##########################################
def get_Number_Of_Files(inputData):

    numOfFiles = 0

    # 여기서부터 구현 -------------------------> (1)

    for data in inputData:
        if not data.endswith("/"):
            numOfFiles += 1

    # <----------------------------여기까지 구현 (1)

    return numOfFiles


##########################################
# 디렉토리의 개수를 계산하는 기능
# @param    inputData   입력 데이터 (경로 문자열 목록)
# @return   디렉토리의 개수
##########################################
def get_Number_Of_Directories(inputData):

    numOfDir = 0

    # 여기서부터 구현 -------------------------> (1)

    dirSet = set()  # 중복 제거를 위해 Set 자료구조를 사용함

    for data in inputData:
        while data.find("/") > -1:
            data = data[0:data.rfind("/")]
            dirSet.add(data)

    numOfDir = len(dirSet)

    # <----------------------------여기까지 구현 (1)

    return numOfDir

```

# my_find_path_run


```python
#-----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 PathRun.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
#-----------------------------------------------
#from my_find_path.Path import *
import sys
sys.my_find_path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    printInput(inputData)

    numOfFiles = get_Number_Of_Files(inputData)
    printNumberOfFiles(numOfFiles)

    numOfDirs = get_Number_Of_Directories(inputData)
    printNumberOfDirectories(numOfDirs)


#########################
# inputData 가져오는 함수
#########################
def loadData():

    ##################
    # 제공 데이터 1
    ##################
    inputData = [
        "A/B/C/A.TXT",
        "A/CC/D/",
        "A/DD/E.TXT",
        "A/CC/README",
        "A/DD/LL/"
    ]

    ##################
    # 제공 데이터 2
    ##################
    # inputData = [
    #     "BB/HELP/DIC/",
    #     "BB/CC/D/",
    #     "BB/DD/T.PNG",
    #     "BB/CC/O.PNG",
    #     "BB/DD/BB/HELP",
    #     "BB/DD/BB/CC.EXE",
    #     "BB/BB/BB/"
    # ]

    return inputData


###################################
# 출력을 위한 함수들
###################################
def printInput(inputData):
    print('[초기입력데이터]')
    for data in inputData:
        print(data)
    printLine()


def printNumberOfFiles(numOfFiles):
    print("[파일의 개수] {0}개".format(numOfFiles))
    printLine()


def printNumberOfDirectories(numOfDir):
    print("[디렉토리의 개수] {0}개".format(numOfDir))
    printLine()


def printLine():
    print("-" * 40)


#####################################
# 메인 함수 실행
#####################################
if __name__ == '__main__':
    main()

```

    [초기입력데이터]
    A/B/C/A.TXT
    A/CC/D/
    A/DD/E.TXT
    A/CC/README
    A/DD/LL/
    ----------------------------------------
    [파일의 개수] 3개
    ----------------------------------------
    [디렉토리의 개수] 7개
    ----------------------------------------
    

# my_iceberg_compute


```python
##########################################
# 현재 빙산 지도에서 내부 물을 구분하는 기능
#
# @param    icebergMap   빙산 지도 데이터
# 	 * @return int[][] "내부 물"을 9로 변경한 빙산 지도 데이터
# @return   "내부 물"을 9로 변경한 빙산 지도 데이터
##########################################

def convert_inner_water(inputData):

    innerMap = None

    # 여기서부터 구현 -------------------------> (1)
    
    rowSize = len(inputData)
    colSize = len(inputData[0])

    innerMap = [[0 for x in range(colSize)] for x in range(rowSize)]

    # 물인데 벽인 경우 -1 로 초기화
    for i in range(rowSize):
        for j in range(colSize):
            if inputData[i][j] == 0:
                if i == 0 or i == (rowSize - 1) or j == 0 or j == (rowSize - 1):
                    innerMap[i][j] = -1
            else:
                innerMap[i][j] = inputData[i][j]

    # 벽 안쪽에 대해 물 체크
    for i in range(max(rowSize, colSize)-1):
        checkOut_Water(innerMap)

    # 내부 물 9로 체크
    check_inner_water(innerMap)

    # -1을 다시 0으로 변경
    rollback_out_water(innerMap)

    # <----------------------------여기까지 구현 (1)

    return innerMap


def checkOut_Water(innerMap):
    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            if innerMap[i][j] == 0:
                around = get_around(innerMap, i, j)
                for a in around:
                    if a == -1:
                        innerMap[i][j] = -1
                        break


def get_around(innerMap, row, col):
    up, right, down, left = -9, -9, -9, -9

    if row != 0:
        up = innerMap[row-1][col]

    if col != 0:
        left = innerMap[row][col-1]

    if row != len(innerMap) - 1:
        down = innerMap[row+1][col]

    if col != len(innerMap[0]) - 1:
        right = innerMap[row][col+1]

    return up, right, down, left


def check_inner_water(innerMap):
    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            if innerMap[i][j] == 0:
                innerMap[i][j] = 9


def rollback_out_water(innerMap):
    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            if innerMap[i][j] == -1:
                innerMap[i][j] = 0


##########################################
# 몇 년 후 빙산이 모두 사라지는지 구하는 기능
#
# @param    icebergMap		빙산 지도 데이터
# @return   빙산이 모두 사라지는 년 수
##########################################
def get_collapse_Year(icebergMap):

    collYear = 0

    # 여기서부터 구현 -------------------------> (1)

    innerMap = convert_inner_water(icebergMap)

    while has_ice(innerMap):
        collYear += 1
        innerMap = warm(innerMap)
        innerMap = convert_inner_water(innerMap)

    # <----------------------------여기까지 구현 (1)

    return collYear


def warm(icebergMap):
    import copy
    innerMap = copy.deepcopy(icebergMap)

    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            val = innerMap[i][j]

            if 1 <= val <= 4:
                around = get_around(innerMap, i, j)
                outWaterCount = 0
                for a in around:
                    if a == 0:
                        outWaterCount += 1

                innerMap[i][j] = max(val - outWaterCount, 0)

    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            if innerMap[i][j] == 9:
                innerMap[i][j] = 0

    return innerMap


def has_ice(innerMap):
    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            if innerMap[i][j] != 0:
                return True

    return False


def printMap(dataList, collYear):
    print("{0} ------------------------".format(collYear))
    for row in dataList:
        for data in row:
            print("{0:5d}".format(data), end='\t')
        print()
    print()
```

# my_iceberg_compute_run



```python
# -----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 Iceberg.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# -----------------------------------------------
#from my_iceberg_compute.Iceberg import *
import sys
sys.my_find_path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    printInput(inputData)

    innerMap = convert_inner_water(inputData)
    printInnerWaterMap(innerMap)

    collYear = get_collapse_Year(innerMap)
    printCollapseYear(collYear)


#########################
# inputData 가져오는 함수
#########################
def loadData():

    ##################
    # 제공 데이터 1
    ##################
    inputData = [
        [0, 0, 0, 0],
        [0, 0, 4, 0],
        [0, 4, 0, 4],
        [0, 4, 0, 4],
        [0, 4, 4, 4],
        [0, 0, 0, 0]
    ]

    ##################
    # 제공 데이터 2
    ##################
    # inputData = [
    #     [0, 0, 0, 0, 4, 4],
    #     [0, 0, 0, 4, 0, 4],
    #     [0, 4, 4, 0, 4, 4],
    #     [0, 4, 0, 0, 4, 0],
    #     [4, 4, 4, 4, 4, 0],
    #     [0, 4, 0, 0, 0, 0]
    # ]

    return inputData


###################################
# 출력을 위한 함수들
###################################
def printInput(inputData):
    print("---------------- 초기 입력 데이터 ----------------")
    print("[지도]")
    printList(inputData)


def printInnerWaterMap(innerMap):
    print('########## 현재 지도에서 외부 물을 구분 ##########')
    printList(innerMap)


def printCollapseYear(collYear):
    print('##### 몇 년 후 빙산이 모두 사라지는지 구하기 #####')
    print(collYear)


def printList(dataList):
    for row in dataList:
        for data in row:
            print("{0:5d}".format(data), end='\t')
        print()
    print()


#####################################
# 메인 함수 실행
#####################################
if __name__ == '__main__':
    main()

```

    ---------------- 초기 입력 데이터 ----------------
    [지도]
        0	    0	    0	    0	
        0	    0	    4	    0	
        0	    4	    0	    4	
        0	    4	    0	    4	
        0	    4	    4	    4	
        0	    0	    0	    0	
    
    ########## 현재 지도에서 외부 물을 구분 ##########
        0	    0	    0	    0	
        0	    0	    4	    0	
        0	    4	    9	    4	
        0	    4	    9	    4	
        0	    4	    4	    4	
        0	    0	    0	    0	
    
    ##### 몇 년 후 빙산이 모두 사라지는지 구하기 #####
    4
    

# my_one_card


```python
##########################################
# 카드 문자열이 원카드 룰에 맞는지 여부를 판별하는 기능
# @param    inputData		입력데이터 (문자열 배열)
# @return   boolean			원카드 룰 적합 여부 (true/false)
##########################################
def check_valid_Onecard_Rule(inputData):

    result = True

    # 여기서부터 구현 -------------------------> (1)

    for i in range(len(inputData)-1):
        card1 = inputData[i]
        card2 = inputData[i+1]

        if not (card1[0] == card2[0] or card1[1] == card2[1]):
            result = False
            break

    # <----------------------------여기까지 구현 (1)

    return result

```

# my_one_card_run


```python
# -----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 OneCard.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# -----------------------------------------------
#from onecard.OneCard import *
import sys
sys.my_find_path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    printInput(inputData)
    result = check_valid_Onecard_Rule(inputData)
    printResult(result)


#########################
# inputData 가져오는 함수
#########################
def loadData():

    ##################
    # 제공 데이터 1
    ##################
    inputData = ["S4", "H4", "D4", "D9", "H9", "H4", "H2", "S2"]

    ##################
    # 제공 데이터 2
    ##################
    # inputData = ["C5", "H5", "D2", "D6", "D3", "S3"]

    return inputData


###################################
# 출력을 위한 함수들
###################################
def printInput(inputData):
    print('[초기입력데이터]')
    print(inputData)
    print()


def printResult(result):
    print('[원카드 룰 적합 여부]')
    print(result)


#####################################
# 메인 함수 실행
#####################################
if __name__ == '__main__':
    main()

```

    [초기입력데이터]
    ['S4', 'H4', 'D4', 'D9', 'H9', 'H4', 'H2', 'S2']
    
    [원카드 룰 적합 여부]
    True
    

# my_sum_of_matrix


```python
##########################################
# 가로(행)의 합을 추가하는 기능
# @param    inputData		입력데이터 (이중 리스트)
# @return   가로(행)의 합이 추가된 이중 리스트
##########################################
def get_sum_of_horizon(inputData):

    summedData = None

    # 여기서부터 구현 -------------------------> (1)

    """
    summedData = inputData.copy() 코드로 inputData를 복사하면
    얕은 복사(shallow copy)로 참조가 복사되기 때문에
    summedData를 변경하게 되면 inputData도 같이 변경됨.
    시험 결과에는 관계없으나
    원본 입력 데이터를 보존하는 관점에서
    copy모듈의 deepcopy() 함수를 사용하여 깊은 복사(deep copy)를 수행하면
    inputData의 값만 summedData로 복사되어 원본 입력 데이터가 보존됨
    """

    import copy
    summedData = copy.deepcopy(inputData)

    for row in summedData:
        sum = 0
        for data in row:
            sum += data

        row.append(sum)

    # <----------------------------여기까지 구현 (1)

    return summedData


##########################################
# 중앙 열을 기준으로 좌우 교환한 후, 세로(열)의 합을 추가하는 기능
#
# @param    summedData		가로(행)의 합이 추가된 이중 리스트
# @return   좌우 교환 후 세로(열)의 합이 추가된 이중 리스트
##########################################
def get_sum_of_vert(summedData):

    resultData = None

    # 여기서부터 구현 -------------------------> (1)
    import copy
    resultData = copy.deepcopy(summedData)

    vsize = len(resultData[0])
    """
    Python 3.x는 5사5입 방식으로 round(2.5) -> 2, round(3.5) -> 4 가 되므로 round() 함수 사용 시 유의할 것
    여기서는 간단히 int로 소수점을 자른 후 열의 개수가 홀수일 경우 +1 하는 방식으로 계산함
    """
    idx = int(vsize / 2)
    if vsize % 2 == 1:
        idx += 1

    # 위치 교환
    for row in resultData:
        for i in range(int(vsize / 2)):
            row[i], row[i+idx] = row[i+idx], row[i]

    # 세로의 합을 위한 빈 리스트 추가
    hsize = len(resultData)
    resultData.append([0 for x in range(vsize)])

    # 세로 합 계산
    for j in range(vsize):
        s = 0
        for i in range(len(resultData)-1):
            s += resultData[i][j]

        resultData[hsize][j] = s

    # <----------------------------여기까지 구현 (1)

    return resultData

```

# my_sum_of_matrix_run


```python
# -----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 MatrixSum.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# -----------------------------------------------
#from my_sum_of_matrix.MatrixSum import *
import sys
sys.my_find_path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    printInput(inputData)

    summedData = get_sum_of_horizon(inputData)
    printHorizontalData(summedData)

    resultData = get_sum_of_vert(summedData)
    printVerticalData(resultData)


#########################
# inputData 가져오는 함수
#########################
def loadData():

    ##################
    # 제공 데이터 1
    ##################
    inputData = [
        [10, 20, 30],
        [40, 50, 60],
        [70, 80, 90]
    ]

    ##################
    # 제공 데이터 2
    ##################
    # inputData = [
    #     [82, 69, 46, 20,  5, 74],
    #     [98, 40, 21, 34, 29, 21],
    #     [59, 99, 50, 39, 33, 76],
    #     [14, 14,  7, 67, 24,  5],
    #     [98,  9, 46, 21, 49, 50],
    #     [24, 19, 37, 11, 35, 66],
    #     [11, 30, 87,  5, 59, 78],
    #     [28, 95, 29, 79, 35, 99],
    #     [23, 21, 79, 74, 80, 41],
    #     [84, 18, 36, 83, 27, 20]
    # ]

    return inputData


###################################
# 출력을 위한 함수들
###################################
def printInput(inputData):
    print('[입력2차원배열크기(행,열)]')
    print("{0}, {1}".format(len(inputData), len(inputData[0])))
    print()

    print('[초기입력데이터]')
    printList(inputData)


def printHorizontalData(summedData):
    print('[가로(행)의 합을 추가 결과]')
    printList(summedData)


def printVerticalData(resultData):
    print('[중앙 열을 기준으로 좌우 교환한 후, 세로(열)의 합 추가 결과]')
    printList(resultData)


def printList(dataList):
    for row in dataList:
        for data in row:
            print("{0:5d}".format(data), end='\t')
        print()
    print()


#####################################
# 메인 함수 실행
#####################################
if __name__ == '__main__':
    main()

```

    [입력2차원배열크기(행,열)]
    3, 3
    
    [초기입력데이터]
       10	   20	   30	
       40	   50	   60	
       70	   80	   90	
    
    [가로(행)의 합을 추가 결과]
       10	   20	   30	   60	
       40	   50	   60	  150	
       70	   80	   90	  240	
    
    [중앙 열을 기준으로 좌우 교환한 후, 세로(열)의 합 추가 결과]
       30	   60	   10	   20	
       60	  150	   40	   50	
       90	  240	   70	   80	
      180	  450	  120	  150	
    
    

# my_solve_keypad


```python
##########################################
# 문항설명 2번의 "가", "나"의 유효성 검증 규칙을 검사하는 기능
#
# @param    inputData		유효성을 검증할 키패드 암호
# @return   "가", "나" 유효성 검증 결과
##########################################
def check_Simple_Validate(inputData):

    valid = True

    # 여기서부터 구현 -------------------------> (1)

    # 가. 입력되는 값은 숫자로 이루어져 있으며 최소 6자리, 최대 15자리로 구성된다
    if not (inputData.isdigit() and 6 <= len(inputData) <= 15):
        valid = False
        return valid

    # 나. 우측과 같이 숫자 키패드에서 직선/대각선으로 배치된 숫자를 3개 이상 연결되도록 연속하여 일렬로 사용할 수 없다.
    xlist = [
        "789", "456", "123", "741", "852", "963", "753", "951", "520",
        "987", "654", "321", "147", "258", "369", "357", "159", "025"
    ]

    for xword in xlist:
        if inputData.find(xword) > -1:
            valid = False
            break

    # <----------------------------여기까지 구현 (1)

    return valid


##########################################
# 문항설명 2번의 "다", "라"의 유효성 검증 규칙을 검사하는 기능
#
# @param    inputData		유효성을 검증할 키패드 암호
# @return   "다", "라" 유효성 검증 결과
##########################################
def check_Complex_Validate(inputData):

    valid = True

    # 여기서부터 구현 -------------------------> (1)

    # 다. 동일한 숫자를 연속 3회 이상 입력할 수는 없다. (입력으로 *, #이 들어오는 경우는 없음)
    for i in range(len(inputData) - 2):
        if inputData[i] == inputData[i+1] == inputData[i+2]:
            valid = False
            break

    # 라. 전체 패스워드 중 동일패턴(2자리이상)이 연속 존재할 수 없다. (입력으로 *, #이 들어오는 경우는 없음)
    maxSize = int(len(inputData) / 2)
    # 패턴 사이즈 루프 (2자리 ~ 전체길이/2)
    for size in range(2, maxSize + 1):
        # 체크 시작 지점 루프 (0번 ~ (전체길이 - 패턴 사이즈))
        for i in range(0, len(inputData)-size):
            preValue = None
            # 체크 루프 (i번 ~ 전체길이, Step 패턴 사이즈)
            for j in range(i, len(inputData), size):
                if preValue is not None:
                    if preValue == inputData[j:j+size]:
                        valid = False
                        break

                preValue = inputData[j:j+size]

            if not valid:
                break

        if not valid:
            break

    # <----------------------------여기까지 구현 (1)

    return valid

```

# my_solve_keypad_run


```python
# ----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 KeyPad.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# ----------------------------------------------
#from my_solve_keypad.KeyPad import *
import sys
sys.my_find_path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()

    printTitle1()
    for data in inputData[0:3]:
        result = check_Simple_Validate(data)
        printResult(data, result)

    printTitle2()
    for data in inputData[3:6]:
        result = check_Complex_Validate(data)
        printResult(data, result)


#########################
# inputData 가져오는 함수
#########################
def loadData():

    ##################
    # 제공 데이터 1
    ##################
    inputData = [
        "1234567890*",
        "12345",
        "135135135",
        "2688812",
        "6482917350",
        "262610912"
    ]

    ##################
    # 제공 데이터 2
    ##################
    # inputData = [
    #     "59341864",
    #     "1234567890123456",
    #     "2753312",
    #     "2613213212",
    #     "12459865",
    #     "137988137988"
    # ]

    return inputData


###################################
# 출력을 위한 함수들
###################################
def printTitle1():
    print("------------------------------")
    print("[가,나 유효성 검증 결과]")


def printTitle2():
    print("------------------------------")
    print("[다,라 유효성 검증 결과]")


def printResult(inputData, result):
    print("입력 데이터 : " + inputData)
    print("유효성 검증 결과 : " + str(result))
    print()


#####################################
# 메인 함수 실행
#####################################
if __name__ == '__main__':
    main()

```

    ------------------------------
    [가,나 유효성 검증 결과]
    입력 데이터 : 1234567890*
    유효성 검증 결과 : False
    
    입력 데이터 : 12345
    유효성 검증 결과 : False
    
    입력 데이터 : 135135135
    유효성 검증 결과 : True
    
    ------------------------------
    [다,라 유효성 검증 결과]
    입력 데이터 : 2688812
    유효성 검증 결과 : False
    
    입력 데이터 : 6482917350
    유효성 검증 결과 : True
    
    입력 데이터 : 262610912
    유효성 검증 결과 : False
    
    

# my_solve_travel_time


```python
##########################################
# 셔틀을 타지 않고 출발지에서 도착지까지 최소 이동하는 시간(초)을 구하는 기능
#
# @param    bicycleStation		자전거 보관소가 있는 건물 목록
# @param    start				출발지
# @param    destination			도착지
# @return   셔틀을 타지 않고 최소 이동 시간
##########################################
def get_TravelTime_Without_Shuttle(bicycleStation, start, destination):

    my_solve_travel_time = 0

    ## 여기서부터 구현 -------------------------> (1)
    # 도보 이동 240초, 자전거 70초, 셔틀 20초

    startLoc = int(start[1:])
    endLoc = int(destination[1:])
    # 도보 이동 시간
    my_solve_travel_time = abs(endLoc - startLoc) * 240

    # 1. 출발지에서 가장 가까운 자전거 보관소를 찾고 거기까지의 도보 이동시간 계산
    biStartLoc = startLoc
    startTime = 12 * 240  # 이동 시간 최대치

    for i in range(len(bicycleStation)):
        biLoc = int(bicycleStation[i][1:])
        tempTime = abs(biLoc - startLoc) * 240
        if startTime > tempTime:
            startTime = tempTime
            biStartLoc = biLoc

    # 도착지에서 가장 가까운 자전거 보관소를 찾고
    # 1번의 이동시간 + 자전거 이동시간 + 도착지까지 도보 이동시간
    for i in range(len(bicycleStation)):
        biLoc = int(bicycleStation[i][1:])
        if biLoc != startLoc:
            biTime = abs(biLoc - biStartLoc) * 70 + abs(endLoc - biLoc) * 240 + startTime
            if my_solve_travel_time > biTime:
                my_solve_travel_time = biTime

    ## <----------------------------여기까지 구현 (1)

    return my_solve_travel_time


##########################################
# 셔틀 탑승이 가능할 때, 출발지에서 도착지까지 최소 이동 시간(초)을 구하는 기능
#
# @param    bicycleStation		자전거 보관소가 있는 건물 목록
# @param    start				출발지
# @param    destination			도착지
# @param    departure			출발시간
# @return   셔틀을 타지 않고 최소 이동 시간
##########################################
def get_Travel_Time(bicycleStation, start, destination, departure):

    my_solve_travel_time = 0

    ## 여기서부터 구현 -------------------------> (1)
    currentTime = departure.split(":")
    currentMin = int(currentTime[1])

    startLoc = int(start[1:])
    endLoc = int(destination[1:])

    # 출발지에서 셔틀 타러 가는 시간
    toBusTime = 240 * min(abs(1 - startLoc), abs(12 - startLoc))
    # 셔틀 도착지에서 도착지까지 가는 시간
    fromBusTime = 240 * min(abs(1 - endLoc), abs(12 - endLoc))
    # 셔틀 대기 시간
    waitTime = 60 * (10 - (currentMin + int(toBusTime / 60)) % 10)
    # 셔틀 총 소요 시간
    busTime = (20 * 11) + toBusTime + fromBusTime + waitTime

    # 셔틀 이용 시 시간과 자전거 이용 시 시간 중 최소값
    my_solve_travel_time = min(busTime, get_TravelTime_Without_Shuttle(bicycleStation, start, destination))

    ## <----------------------------여기까지 구현 (1)

    return my_solve_travel_time

```

# my_travelTime_run



```python
# -----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 TravelTime.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# -----------------------------------------------
#from traveltime.TravelTime import *
import sys
sys.my_find_path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    bicycle = inputData[0]
    start = inputData[1]
    destination = inputData[2]
    departure = inputData[3]

    printInput(bicycle, start, destination, departure)

    # 1. 셔틀을 타지 않고 출발지에서 도착지까지 최소 이동하는 시간(초)을 구하는 기능
    time1 = get_TravelTime_Without_Shuttle(bicycle, start, destination)
    printResult1(time1)

    # 2. 셔틀 탑승이 가능할 때, 출발지에서 도착지까지 최소 이동 시간(초)을 구하는 기능
    time2 = get_Travel_Time(bicycle, start, destination, departure)
    printResult2(time2)


#########################
# inputData 가져오는 함수
#########################
def loadData():

    ##################
    # 제공 데이터 1
    ##################
    inputData = [
        ["E2", "E5", "E7", "E10"],
        "E2",
        "E9",
        "12:00"
    ]

    ##################
    # 제공 데이터 2
    ##################
    # inputData = [
    #     ["E1", "E4", "E7", "E10", "E12"],
    #     "E11",
    #     "E2",
    #     "13:25"
    # ]

    return inputData


###################################
# 출력을 위한 함수들
###################################
def printInput(bicycle, start, destination, departure):
    print("[입력값]")
    print("자전거보관소: {0}".format(bicycle))
    print("출발지: {0}".format(start))
    print("도착지: {0}".format(destination))
    print("출발시간: {0}".format(departure))
    print()


def printResult1(time):
    print("[도보와 자전거 이용 최소 시간]")
    print("{0}초".format(time))
    print()


def printResult2(time):
    print("[최소시간]")
    print("{0}초".format(time))
    print()


#####################################
# 메인 함수 실행
#####################################
if __name__ == '__main__':
    main()

```

    [입력값]
    자전거보관소: ['E2', 'E5', 'E7', 'E10']
    출발지: E2
    도착지: E9
    출발시간: 12:00
    
    [도보와 자전거 이용 최소 시간]
    800초
    
    [최소시간]
    800초
    
    


```python

```
