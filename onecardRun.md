# -----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 OneCard.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
# -----------------------------------------------
from onecard.OneCard import *
import sys
sys.path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    printInput(inputData)
    result = isValidOnecardRule(inputData)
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
