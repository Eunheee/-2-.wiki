    # -*- coding:utf-8 -*-

    human = [] # human = [ [사용자, [친구들], [트윗틀] ] ]
    userinfo = {} # {usernum,username}
    tweetdic = {} # { (단어, 횟수 )}
    selecteduser = [] # for question 4, 5
    removeduser = []
    def datamining():
        global human #전체 목록 
        ftxt = open('friend.txt')
        wtxt = open('word.txt')
        f = open('new.txt','w')
        utxt = open('user.txt')
        global userinfo
        # initiate
        human =[]
        userinfo= {}
        selecteduser = []
        removeduser = []
        ## make userinfo dictionary
        while 1:
            line = utxt.readline()
            if not line: break
            line = line.rstrip('\n')
            usernum = line #user number
            line = utxt.readline() 
            line = utxt.readline() #user name
            line = line.rstrip('\n')
            username = line
            userinfo[usernum] = username # make dictionary
            line = utxt.readline() #빈 줄 
            if not line: break

        #### 친구 추가 ###
        line = ftxt.readline()
        line = line.rstrip('\n')
        while 1:
            if not line: break
            person = []
            friendlist = []
            person.append(line) # 해당 사용자
            line = ftxt.readline()
            line = line.rstrip('\n')
            friendlist.append(line) # 친구 추가
            line = ftxt.readline() # 빈줄
            line = line.rstrip('\n')
            line = ftxt.readline()
            line = line.rstrip('\n')
            while line == person[0] : # 같은 사용자면 친구추가
                line = ftxt.readline()
                line = line.rstrip('\n')
                friendlist.append(line) # 친구 추가
                line = ftxt.readline() # 빈줄 
                line = ftxt.readline() # 다음 사용자
                line = line.rstrip('\n')
            person.append(friendlist) #[사용자,[친구들]]
            human.append(person) # 전체 목록에 [사용자,친구목록] 추가

        #### 트윗 추가 ###
        line = wtxt.readline() # 사용자
        line = line.rstrip('\n')
        while 1:
            if not line: break
            tweeter = line
            tweetlist = []
            idx = 0
            for i in human: # 전체목록에서 사용자 위치 찾는다
                if i[0] == tweeter:
                    break
                else :
                    idx = idx+1
            line = wtxt.readline() # 두번째 줄 생략
            line = wtxt.readline() # 트윗내용
            line = line.rstrip('\n')
            tweetlist.append(line)
            line = wtxt.readline() # 빈줄
            line = wtxt.readline()
            line = line.rstrip('\n')
            while line == tweeter :  # 같은 사용자면 트윗추가
                line = wtxt.readline() # 두번째줄 생략
                line = wtxt.readline() # 트윗내용
                line = line.rstrip('\n')
                tweetlist.append(line)
                line = wtxt.readline() # 빈줄
                line = wtxt.readline() # 다음 사용자 
                line = line.rstrip('\n')
            human[idx].append(tweetlist) # [사용자,[친구들],[트윗들]]
        ftxt.close()
        utxt.close()
        wtxt.close()


    def main():
        print("\nterm project 으니")
        print("0. Read data files")
        print("1. display statistics")
        print("2. Top 5 most tweeted words")
        print("3. Top 5 most tweeted users")
        print("4. Find users who tweeted a word")
        print("5. Find all people who are friends of the above users")
        print("6. Delete all mentions of a word")
        print("7. Delete all users who mentioned a word")
        print("8. Find strongly connected components")
        print("9. Find shortest path from a given user")
        print("99. Quit\n")
        select = input("Select Menu: ")
        if select == 0:
            func0()
            main()
        elif select == 1:
            func1()
            main()
        elif select == 2:
            func2()
            main()
        elif select == 3:
            func3()
            main()
        elif select == 4:
            func4()
            main()
        elif select == 5:
            func5()
            main()
        elif select == 6:
            func6()
            main()
        elif select == 7:
            func7()
            main()
        elif select == 8:
            func8()
            main()
        elif select == 9:
            func9()
            main()
        elif select == 99:
            func99()
            main()
        else :
            print("제대로 입력해주세요")
            main()

    def func0():
        global totaluser
        global totalfriend
        global totaltweet
        print("0번실행")
        datamining()
        totalfriend=0
        totaltweet=0
        totaluser=len(human)
        for i in human:
            totalfriend+=len(i[1])
            totaltweet+=len(i[2])

        print '### Read data files ###'
        print "Total users: ", totaluser
        print "Total friendship records: ",totalfriend
        print "Total tweets: ",totaltweet
        
    def func1():
        print("1번실행")	
        global totaluser
        global human #전체 목록 
        if human == []:
            print '0번을 먼저 실행시켜 주세요'
            return
        #print human
        """
        for i in human:
            f.write('[')
            f.write(i[0])
            f.write(',[')
            for j in i[1] :
                f.write(j)
                f.write(',')
            f.write(']')
            f.write('[')
            for j in i[2] :
                f.write(j)
                f.write(',')
            f.write(']]\n')
        """
        """
        for i in human:
            for j in i[1] :
                f.write(j)
                f.write(',')
            f.write('\n')
        """

        ##  solve problem ##
        friendsum=0
        friendmin=len(human[0][1])
        friendmax=len(human[0][1])
        tweetmin=len(human[0][2])
        tweetmax=len(human[0][2])
        tweetsum=0
        for i in human :
            friendsum+=len(i[1])
            if friendmin >= len(i[1]): # find min friends
                friendmin = len(i[1])
            if friendmax <= len(i[1]): # find max friends
                friendmax = len(i[1])
            tweetsum+=len(i[2])
            if tweetmin >= len(i[2]): # find min friends
                tweetmin = len(i[2])
            if tweetmax <= len(i[2]): # find max friends
                tweetmax = len(i[2])

        print '### display statistics ###'
        print "Average number of friends: ",friendsum/len(human)
        print "Minimum friends: ",friendmin
        print "Maximum number of friends: ",friendmax
        print "Average tweets per user: ",tweetsum/len(human)
        print "Minimum tweets per user: ",tweetmin
        print "Maximum tweets per user: ",tweetmax
        #f.close()
        #ftxt.close()
        #wtxt.close()

    def func2():
        print("2번실행")
        # 2. Top 5 most tweeted words #
        global tweetdic
        tweetdic = {}
        global human
        if human == [] :
            print '0번을 먼저 실행시켜 주세요'
            return

        for i in human:
            for tweet in i[2] :
                if tweet not in tweetdic :
                    tweetdic[tweet] = 1
                else :
                    tweetdic[tweet] = tweetdic[tweet]+1
        #print tweetdic
        """
        input_file=open('new2.txt', "w")
        for k, v in tweetdic.items():
            line = '{}, {}'.format(k, v) 
            input_file.write(line)
            input_file.write('\n')
        input_file.close()
        """
        # sorted(tweetdic.items(), key=lambda x: x[1])
        sortedlist =  sorted(tweetdic.items(), key=lambda x: x[1]) #[(단어,횟수),...] 를 횟수에 따라 sorting한다 
        print '### Top 5 most tweeted words ###'
        print 'Top1 (count:',sortedlist[-1][1],'): ', sortedlist[-1][0]
        print 'Top2 (count:',sortedlist[-2][1],'): ', sortedlist[-2][0]
        print 'Top3 (count:',sortedlist[-3][1],'): ', sortedlist[-3][0]
        print 'Top4 (count:',sortedlist[-4][1],'): ', sortedlist[-4][0]
        print 'Top5 (count:',sortedlist[-5][1],'): ', sortedlist[-5][0]



    def func3():
        print("3번실행")
        # 3. Top 5 most tweeted users" #
        userdic = {}
        global userinfo
        global human
        """
        if userinfo == {} :
            print '0번을 먼저 실행시켜 주세요'
            return
        """
        
        if human == [] :
            print '0번을 먼저 실행시켜 주세요'
            return

        for user in human :
            userdic[user[0]]=len(user[2])
        sortedlist =  sorted(userdic.items(), key=lambda x: x[1])
        print '### Top 5 most tweeted users ###'
        print 'Top1 (count:',sortedlist[-1][1],'): ', userinfo.get(sortedlist[-1][0])
        print 'Top2 (count:',sortedlist[-2][1],'): ', userinfo.get(sortedlist[-2][0])
        print 'Top3 (count:',sortedlist[-3][1],'): ', userinfo.get(sortedlist[-3][0])
        print 'Top4 (count:',sortedlist[-4][1],'): ', userinfo.get(sortedlist[-4][0])
        print 'Top5 (count:',sortedlist[-5][1],'): ', userinfo.get(sortedlist[-5][0])

    def func4():
        print("4번실행")
        # 4. Find users who tweeted a word #
        global userinfo
        global human
        global selecteduser
        selecteduser = []
        if human == [] :
            print '0번을 먼저 실행시켜 주세요'
            return

        inputword = raw_input("input word: ")
        #print type(inputword)
        #print inputword
        """"
        ww=unicode(inputword, 'cp949').encode('utf-8') 
        print www
        for user in human:
            if user[2].count(www) > 0 :
                selecteduser.append(userinfo.get(user[0]))
        print selecteduser
        """
        for user in human:
            if user[2].count(str(inputword)) > 0 : #한국어 입력 문제 
                selecteduser.append(userinfo.get(user[0]))
        print selecteduser

    def func5():
        print("5번실행")
        # 5. Find all people who are friends of the above users #
        print '### Find all people who are friends of at least one of the above found users ###'
        global selecteduser
        if selecteduser == [] :
            print '4번을 먼저 실행시켜 주세요 or 해당 유져는 친구가 없습니다'
            return
        print selecteduser
        for user in selecteduser :
            for i in human:
                if userinfo.get(i[0]) == user :
                    print "------"
                    print 'User :',user
                    print "User's friend :",
                    for j in i[1]:
                        print userinfo.get(j),', ',
                    print "\n------"



    def func6():
        print("6번실행")
        # Delete all mentions of a word #
        global human
        global removeduser
        inputword = raw_input("input word: ")
        removeduser = []
        for i in human :
            if inputword in i[2] :
                i[2].remove(inputword) #해당 트윗 삭제 
                removeduser.append(i[0])
        print "------"
        print '[+] User who used a word '
        for i in removeduser :
            print userinfo.get(i),', ',
        print "\n------"



    def func7():
        print("7번실행")
        print '### Delete all users who mentioned a word ###'
        # Delete all users who mentioned a word
        global human
        global removeduser
        if removeduser != [] :  # 6번기능의 연장선에서 실행하는 것이라면 
            for i in removeduser :
                for j in human :
                    if j[0] == i :
                        human.remove(j)
        else :   # 6번과 독립된 기능이라면 
            inputword = raw_input("input word: ")
            for i in human :
                if inputword in i[2] :
                    human.remove(i)
                    removeduser.append(i[0])
        print "------"
        print '[+] Removed user '
        for i in removeduser :
            print userinfo.get(i),', ',
        print "\n------"

    def func8():
            print("8번실행")
    def func9():
            print("9번실행")
    def func99():
            print("99번실행")	

    main()
