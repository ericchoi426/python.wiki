##########################################
# 현재 빙산 지도에서 내부 물을 구분하는 기능
#
# @param    icebergMap   빙산 지도 데이터
# 	 * @return int[][] "내부 물"을 9로 변경한 빙산 지도 데이터
# @return   "내부 물"을 9로 변경한 빙산 지도 데이터
##########################################
def convertInnerWater(inputData):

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
        checkOutWater(innerMap)

    # 내부 물 9로 체크
    checkInnerWater(innerMap)

    # -1을 다시 0으로 변경
    rollbackOutWater(innerMap)

    # <----------------------------여기까지 구현 (1)

    return innerMap


def checkOutWater(innerMap):
    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            if innerMap[i][j] == 0:
                around = getAround(innerMap, i, j)
                for a in around:
                    if a == -1:
                        innerMap[i][j] = -1
                        break


def getAround(innerMap, row, col):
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


def checkInnerWater(innerMap):
    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            if innerMap[i][j] == 0:
                innerMap[i][j] = 9


def rollbackOutWater(innerMap):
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
def getCollapseYear(icebergMap):

    collYear = 0

    # 여기서부터 구현 -------------------------> (1)

    innerMap = convertInnerWater(icebergMap)

    while hasIce(innerMap):
        collYear += 1
        innerMap = warm(innerMap)
        innerMap = convertInnerWater(innerMap)

    # <----------------------------여기까지 구현 (1)

    return collYear


def warm(icebergMap):
    import copy
    innerMap = copy.deepcopy(icebergMap)

    for i in range(len(innerMap)):
        for j in range(len(innerMap[0])):
            val = innerMap[i][j]

            if 1 <= val <= 4:
                around = getAround(innerMap, i, j)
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


def hasIce(innerMap):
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