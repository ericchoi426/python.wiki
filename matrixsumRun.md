# -----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 MatrixSum.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# -----------------------------------------------
from matrixsum.MatrixSum import *
import sys
sys.path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    printInput(inputData)

    summedData = getHorizontalSum(inputData)
    printHorizontalData(summedData)

    resultData = getVerticalSum(summedData)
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
