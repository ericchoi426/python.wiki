#-----------------------------------------------
# 이 파일은 수정하면 안되며, 제공된 PathRun.py 파일의
# 함수를 수정해서 프로그램을 완성해야 합니다.
#-----------------------------------------------
from path.Path import *
import sys
sys.path.append("..")


######################
# 메인 함수
######################
def main():
    inputData = loadData()
    printInput(inputData)

    numOfFiles = getNumberOfFiles(inputData)
    printNumberOfFiles(numOfFiles)

    numOfDirs = getNumberOfDirectories(inputData)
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
