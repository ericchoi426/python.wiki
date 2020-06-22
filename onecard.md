##########################################
# 카드 문자열이 원카드 룰에 맞는지 여부를 판별하는 기능
# @param    inputData		입력데이터 (문자열 배열)
# @return   boolean			원카드 룰 적합 여부 (true/false)
##########################################
def isValidOnecardRule(inputData):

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
