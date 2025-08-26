#My mini SO
import random
from cmu_112_graphics import *
#####################################################
#CMU Web Page-https://www.cs.cmu.edu/~112/notes/notes-graphics.html#customColors
def rgbString(red, green, blue):
     return f'#{red:02x}{green:02x}{blue:02x}'
################################################
##APP FUNCTIONS##################################
#################################################
def appStarted(app):
    #Abbrev of app.dim
    w,h = app.width,app.height
    ##############
    #Initial Button Status
    app.startButtonPressed,app.instructions,app.readyButtonPressed,app.breakUp=False,False,False,False
    app.livingRoom,app.kitchen,app.bathroom,app.job,app.closet,app.store =(True,
        False,False,False,False,False)
    initializeButtons(app)
    app.difficulty=app.eDiffB
    app.type=app.nTypeB
    ###Room Initial Status##
    app.roomDict={'Living Room':True,"Bathroom":False,"Kitchen":False, 'Closet':False,'Store':False,
        'Job':False}
    app.outlineC='black'
    #Timer
    app.timerDelay = 500
    ############################################
    #Dictionaries for hair,eye, and skin color
    app.hairOptions={'1':"Tan",'2':"Yellow",'3':"Black",'4':"Red",'5':"Blue"}
    app.eyeOptions={'1':"Brown",'2':"Green",'3':"Black",'4':"Purple",'5':"Blue"}
    shade1,shade2,shade3,shade4,shade5 =(rgbString(84,62,8),rgbString(163,118,8),
    rgbString(226,189,101),rgbString(249, 225, 168),rgbString(255, 242, 211))
    app.skinOptions = {'1':shade1, '2':shade2,'3':shade3,'4':shade4,'5':shade5}
    #Defining prefrences
    app.hKey,app.eKey,app.sKey ='2','1','4'
    app.hairC, app.eyeC,app.skinC=(app.hairOptions[app.hKey],app.eyeOptions[app.eKey],
        app.skinOptions[app.sKey]) 
    ###############################################
    #Body Stats
    app.bodyLen = 150
    app.neckHeight,app.hemHeight=app.height//3 + 50, app.height//3+200
    app.neckWidth,app.hemWidth=20,150 
    app.ltSpot,app.rtSpot= app.width//2-10,app.width//2+10
    app.lbSpot,app.rbSpot = app.width//2-75,app.width//2 +75
    ########################################
    # Initial Status
    app.name= "Sam"
    app.hunger,app.clean,app.assured = 100,100,100
    app.mood = ["happy"]
    app.message=''
    app.gameMessage =''
    app.score = 0
    app.hours=0
    #############################################################
    #Tasks
    #########
    #Feed Task 
    app.feedTaskActive = False
    app.fed = False
    app.wMelPosX,app.wMelPosY = 300,500
    #########
    #Clean Task
    app.cleanTaskActive = False
    app.cleaned =False
    app.dirtC = 'brown4'
    app.potentialDirtSpot=[]
    for i in range(9):
        app.potentialDirtSpot.append((random.randint(w//2 -w//5+30,w//2+w//4-30),
        random.randint(h//2-h//4+30, h//2+h//4-30)))
    app.looPosX, app.looPosY = 300,500
    app.howClean = 0
    app.howClean = app.howClean + app.clean//10
    app.spots= dict()
    ########
    #Job Task
    app.startJob=False 
    initializeContainers(app)
    app.xBall,app.yBall = 0,0
    app.containerColor = ["red",'yellow','green','blue','purple','pink']
    app.conList=[app.redCon,app.yellowCon,app.greenCon,app.blueCon,app.purpleCon,app.pinkCon]
    app.ballColor = app.containerColor[random.randint(0,5)]
    ##################
    #Shopping Task
    app.Shopping = False
    app.money = 50
    app.theStore = store(app)
    #Closet Task
    app.wardrobeChange= False
    app.currCloset = myCloset()
    ####################
    #Clothing
    initializeAndAddClothing(app)
    app.pairs = [app.pairZero,app.pairOne,app.pairTwo,app.pairThree,app.pairFour,app.pairFive]
    app.curPair = app.pairs[0]
    app.pants=[app.pantsZero,app.pantsOne,app.pantsTwo,app.pantsThree,app.pantsFour,
        app.pantsFive]
    app.curPants = app.pants[0]
    app.curDress = app.dresses[0]  
######################
#Local 
def timerFired(app):
    gameDifficulty(app)
    if app.readyButtonPressed == True and app.breakUp==False:
        startLife(app)
        significantOther.regulateMoodAndMessage(app)
        if significantOther.wantsToBreakUp(app) == True:
            app.breakUp = True
    app.gameMessage =''   
    calcScore(app)
def keyPressed(app,event):
    if app.startB.mousePressed(app) == True:
        if(event.key =='Space'):
            app.instructions =True
            #Short cut
    if app.instructions ==True:
        if (event.key =='q'):       
            app.money= 100
            app.hunger,app.clean,app.assured = 50,50,50
    if app.breakUp ==True:
        if (event.key == "r"):
            appStarted(app) 
def mousePressed(app,event):
    app.cx, app.cy = event.x,event.y
    w,h =app.width,app.height
    #Start Button
    if app.startB.mousePressed(app) == True: 
        app.startButtonPressed = True  
    # Easy D Button 
    if app.eDiffB.mousePressed(app) == True: 
        app.difficulty=app.eDiffB
    # Med D Button  
    if app.mDiffB.mousePressed(app) == True: 
        app.difficulty=app.mDiffB
    # Hard D Button
    if app.hDiffB.mousePressed(app) == True: 
        app.difficulty=app.hDiffB   
    #H Type Button
    if app.hTypeB.mousePressed(app) == True: 
       app.type=app.hTypeB
    #CType Button
    if app.cTypeB.mousePressed(app) == True: 
        app.type=app.cTypeB
    #N Type Button
    if app.nTypeB.mousePressed(app) == True: 
        app.type=app.nTypeB
    #Random Button
    if app.randB.mousePressed(app) ==True:
        if app.readyButtonPressed == False:
            randomPref(app)
            app.readyButtonPressed = True
    #Choose Button
    if app.chooseB.mousePressed(app) ==True:
        if app.readyButtonPressed == False:
            getSOPreferences(app)
            app.readyButtonPressed = True
    #Break Up Button   
    if app.breakUpB.mousePressed(app)==True:
        app.breakUp=True
        app.assured,app.clean,app.hunger=0,0,0
    #Living Room
    if app.livRoomB.mousePressed(app)==True:
        roomChange("Living Room",app)
    #Bathroom
    if app.bathroomB.mousePressed(app)==True:
        roomChange("Bathroom",app)
    #Kitchen
    if app.kitchenB.mousePressed(app)==True:
        roomChange("Kitchen",app)
    #Closet
    if app.closB.mousePressed(app)==True:
        roomChange("Closet",app)
        app.wardrobeChange= True
    #Store
    if app.storeB.mousePressed(app)==True:
        roomChange("Store",app)
        app.Shopping = True
    #Job
    if app.jobB.mousePressed(app)==True:
        roomChange("Job",app)
    #Task Button
    if (app.cx > w//3+10 and app.cx <w//3+w//10 and 
        app.cy > h-h//8 and app.cy<h-h//25 and
         app.readyButtonPressed ==True):
        if app.roomDict['Living Room'] == True:
            significantOther.assureSO(app)
        elif app.roomDict['Kitchen'] == True:
            app.wMelPosx,app.wMelPosY = 500,550
            significantOther.feedSO(app)
        elif app.roomDict['Bathroom'] == True:
            significantOther.cleanSO(app) 
        elif app.roomDict['Job'] == True:
            app.xBall, app.yBall = 350,475
            app.startJob=True
    #Clean Task
    if app.cleanTaskActive == True:  
        app.looPosX, app.looPosY= event.x,event.y
        for spot in app.spots:
            (x,y),color = app.spots[spot]
            if (app.looPosX > x-30 and app.looPosX < x + 30
            and app.looPosY > y -30 and app.looPosY < y +30):
                cleaningTask(app,spot)
    #Change Clothing
    if app.wardrobeChange== True:
        for item in app.currCloset.inCloset:
            if item.mousePressed(app,event)==True:
                if accordColorTheory(app,item)==True:
                    significantOther.putOnClothes(app,item)
    #Shopping         
    if app.Shopping == True:
        for item in app.theStore.inStock:
            if item.mousePressed(app,event)==True:
                if enoughMoney(app,item) ==True:
                    app.theStore.boughtClothes(item)
                    app.currCloset.addClothes(item)
                else:
                    app.gameMessage="You do not have enough money"
def mouseDragged(app, event):
    #Hunger Task
    app.wMelPosX, app.wMelPosY = event.x,event.y
    w,h=app.width,app.height
    bodyCen =(app.ltSpot + app.rtSpot)//2 
    if app.feedTaskActive == True:
        if (app.wMelPosX  > bodyCen-w//10 and app.wMelPosX < bodyCen+w//10 and 
            app.wMelPosY > h//3 and app.wMelPosY < h//2+h//10):
            app.fed = True
            significantOther.feedSO(app)
    app.xBall,app.yBall= event.x,event.y
    if app.startJob == True:
        for container in app.conList:
            if container.mouseDragged(app,event) == True:
                if sortedBall(app,container.getColor()) == True:
                    app.money = app.money + 1
                    app.startJob = False
                    app.ballColor = app.containerColor[random.randint(0,5)]
#Initializes all buttons- so appStarted isnt super long
def initializeButtons(app):
    w,h=app.width,app.height
    app.startB = button(app,"Start",w/2,h/2,'DeepPink3',app.startButtonPressed)
    app.eDiffB = settingsButton(app,"Easy",w//10 +30,h//8+55,'SlateBlue3')
    app.mDiffB = settingsButton(app,"Medium",w//2 -w//16,h//8+55,'SlateBlue3')
    app.hDiffB = settingsButton(app,"Hard",w-w//10-w//8 -30,h//8+55,'SlateBlue3')
    app.nTypeB = settingsButton(app,"Needy\nType",w//10+ +30,h//8+160,'SlateBlue2')
    app.cTypeB = settingsButton(app,"Clean \nType",w//2 -w//16,h//8+160,'SlateBlue2')
    app.hTypeB = settingsButton(app,"Hungry\nType",w-w//10-w//8-30 ,h//8+160,'SlateBlue2')  
    app.randB = button(app,"Random",w/2-w//4 ,h-h//6,'SlateBlue1',app.readyButtonPressed)
    app.chooseB = button(app,"Choose",w/2+w//4 ,h -h//6,'SlateBlue1',app.readyButtonPressed)
    app.livRoomB=roomButton(app,'Living Room',w//20,h//2,'green',app.livingRoom)
    app.bathroomB=roomButton(app,'Bathroom',w//20,h//2+h//14,'blue',app.bathroom)
    app.kitchenB=roomButton(app,'Kitchen',w//20,h//2+h//7,'yellow',app.kitchen)
    app.closB=roomButton(app,'Closet',w//20,h//2+h//7+h//14,'pink',app.closet)
    app.storeB=roomButton(app,'Store',w//20,h//2+h//7+h//7,'tan',app.store)
    app.jobB=roomButton(app,'Job',w//20,h//2+h//7+h//7+h//14,'orange',app.job)
    app.breakUpB=button(app,"Break Up",w - 75 ,h-80,'red',app.breakUp)
#Initializes containers for job task
def initializeContainers(app):
    w,h=app.width,app.height
    app.redCon = container(app,"red",w//2-50,w//2,h//5,h//5+50)
    app.yellowCon = container(app,"yellow",w//2-50,w//2,h//5+100,h//5+50+100)
    app.greenCon = container(app,"green",w//2-50,w//2,h//5+200,h//5+50+200)
    app.blueCon= container(app,"blue",w//2+100,w//2+150,h//5,h//5+50)
    app.purpleCon = container(app,"purple",w//2+100,w//2+150,h//5+100,h//5+50+100)
    app.pinkCon =container(app,"pink",w//2+100,w//2+150,h//5+200,h//5+50+200)
##Initializes all the clothing
def initializeAndAddClothing(app):
    #Shoes
    app.pairZero=shoes(app,'white',200,25)
    app.currCloset.addClothes(app.pairZero)
    app.pairOne= shoes(app,"red",200,100)
    app.theStore.addInStock(app.pairOne,"$10")
    app.pairTwo= shoes(app,"orange",200,175)
    app.theStore.addInStock(app.pairTwo,"$5")
    app.pairThree= shoes(app,"yellow",200,250)
    app.theStore.addInStock(app.pairThree,"$8")
    app.pairFour= shoes(app,"green",200,325)
    app.theStore.addInStock(app.pairFour,"$50")
    app.pairFive= shoes(app,"blue",200,400)
    app.theStore.addInStock(app.pairFive,"$12")
     #Pants
    app.pantsZero = pants(app,"gray",300,25)
    app.currCloset.addClothes(app.pantsZero)
    app.pantsOne = pants(app,"red",300,100)
    app.theStore.addInStock(app.pantsOne,"$12")
    app.pantsTwo = pants(app,"orange",300,175)
    app.theStore.addInStock(app.pantsTwo,"$4")
    app.pantsThree = pants(app,"green",300,250)
    app.theStore.addInStock(app.pantsThree,"$16")
    app.pantsFour = pants(app,"blue",300,325)
    app.theStore.addInStock(app.pantsFour,"$9")
    app.pantsFive = pants(app,"purple",300,400)
    app.theStore.addInStock(app.pantsFive,"$10")
    ######
    #Dress
    app.dressZero = dress(app,"black",400,25)
    app.currCloset.addClothes(app.dressZero)
    app.dressOne = dress(app,"red",400,100)
    app.theStore.addInStock(app.dressOne,"$9")
    app.dressTwo = dress(app,"orange",400,175)
    app.theStore.addInStock(app.dressTwo,"$23")
    app.dressThree = dress(app,"green",400,250)
    app.theStore.addInStock(app.dressThree,"$30")
    app.dressFour = dress(app,"blue",400,325)
    app.theStore.addInStock(app.dressFour,"$16")
    app.dressFive = dress(app,"purple",400,400)
    app.theStore.addInStock(app.dressFive,"$11")
    app.dresses = [app.dressZero,app.dressOne,app.dressTwo,app.dressThree,
        app.dressFour,app.dressFive]
###############################################
##### CLASSES##################################
###############################################
# SO Class 
class significantOther:
    def _init_(self,app):
        self.name = app.name
        self.hairC = app.hairC
        self.eyeC = app.eyeC 
        self.skin = app.skinC
    def assureSO(app):
        goodWords={"love",'like','sweet','good','lovely','amazing',
            'wonderful','nice','proud','beautiful','pretty','gorgeous','smart'}
        message=app.getUserInput("Type a reassuring message (make sure you use " 
            "nice words, else it will not be reassuring):")
        if message!= None and message !='':
            for word in goodWords:
                if word  in message:
                    if app.assured >= 80:
                        app.assured =100
                    else:
                        app.assured =app.assured + 20
                    app.message="I have been reassured"
                    return
        app.message="Those words did not \nreassure me :("
    def feedSO(app):
        app.feedTaskActive = True
        if app.fed == True:
            if app.hunger <= 100:
                app.hunger =app.hunger + 5
                app.message='I have been fed'
            else:
                app.message="I am not hungry\n anymore"
            app.feedTaskActive= False
            app.fed = False            
    def cleanSO(app):
        if app.clean >= 95:
                app.message='I am clean enough \n right now'
                return
        app.cleanTaskActive = True
        makeSpotsList(app)
        if app.cleaned == True:
            if app.clean <= 95:
                app.clean =100
            elif allSpotsRemoved(app)==True:
                app.message="I am clean now"
            app.cleanTaskActive = False
            app.cleaned = False      
    def drawSO(app,canvas):
         if (app.startButtonPressed == True and app.readyButtonPressed == True and
          app.breakUp ==False and app.roomDict['Closet']==False and app.roomDict['Store']==False 
           and app.roomDict['Job'] == False):
            w,h=app.width,app.height
            nh,hh =app.neckHeight,app.hemHeight
            bodyCen =(app.ltSpot + app.rtSpot)//2
            #Hands
            canvas.create_oval(app.lbSpot-20,h//2,app.lbSpot-40,h//2+20,
                fill= app.skinC,outline=app.skinC)
            canvas.create_oval(app.rbSpot+20,h//2,app.rbSpot+40,h//2+20,
                fill=app.skinC,outline=app.skinC)
            #L Arms
            canvas.create_line(app.lbSpot-20,h//2+5,(app.ltSpot),nh+30,
                fill='black',width=10)
            #R Arms
            canvas.create_line(app.rbSpot+20,h//2+5,(app.rtSpot),nh+30,
                fill='black',width=10)
            #Neck
            canvas.create_rectangle(bodyCen-10,h//3+20,bodyCen+10,nh,
                fill=app.skinC,outline=app.skinC)
             #Hair
            canvas.create_polygon(bodyCen + w//10, h//3-40, bodyCen-w//10,h/3-40,
                bodyCen-w//8,h//3+40,bodyCen+w//8,h//3+40, fill=app.hairC)
            #Head
            canvas.create_oval(bodyCen - w//10,h//3-40,bodyCen+w//10,h//3+40, 
                fill=app.skinC,outline=app.skinC)
            #Bangs
            e,r = 180,20
            canvas.create_arc((bodyCen-w//9-(r//5),(h//3 -70)+ (r//5)), 
            bodyCen+w//9,(h//3)+20+(3*(r//5)),outline=app.hairC,width = 3,
            style='chord',extent=e, fill=app.hairC)
            #Nose
            noseC,noseO=rgbString(243, 154, 27),rgbString(228, 97, 0)
            canvas.create_polygon(bodyCen,h//3,bodyCen,h//3,bodyCen-7,h//3+15,
                bodyCen+7,h//3+15,fill=noseC,outline=noseO)
            #Face expression
            significantOther.drawMood(app,canvas)
            #Outfit
            significantOther.currentlyWearing(app,canvas)
            #Messages
            significantOther.drawMessage(app,canvas)  
    def figureOutType(app):
        if app.type == app.nTypeB:
            app.type = 'assurance'
        elif app.type == app.cTypeB:
            app.type = 'clean'
        elif app.type == app.hTypeB:
            app.type = 'hunger'
    def regulateMoodAndMessage(app):
        app.mood =['happy']
        app.message = ' I am happy'
        significantOther.figureOutType(app)
        traits = ['assurance','clean','hunger']
        moodDict = {'assurance':app.assured,'clean':app.clean, 'hunger':app.hunger}
        drawMoodDict = {'assurance':'sad', 'clean':'unclean','hunger':'hungry'}
        nonType = [ ]
        nonTypeValue=[]
        #Calculate Values of all status
        for type in traits:
            if type != app.type:
                nonType.append(type)
                nonTypeValue.append(moodDict[type])
        moodEval = ((8 * moodDict[app.type]) + 1* nonTypeValue[0]+ 1 * nonTypeValue[1])//100
        if moodEval <= 50:
            if moodDict[app.type] <= 50:
                if 'happy' in app.mood:
                    app.mood.remove('happy')
                app.message = "My most important\n need - "f"{app.type}- is not \nbeing met"
                app.mood= [drawMoodDict[app.type]]
            else:
                if drawMoodDict[app.type] in app.mood:
                        app.mood.remove(drawMoodDict[app.type])
                if nonTypeValue[0]<= 40:
                    app.message = "I feel "f"{drawMoodDict[nonType[0]]}"
                    app.mood =[drawMoodDict[nonType[0]]]
                if nonTypeValue[1]<= 40: 
                    app.message = "I feel "f"{drawMoodDict[nonType[1]]}"
                    app.mood= [drawMoodDict[nonType[1]]]
                if nonTypeValue[0]<= 40 and nonTypeValue[1]<= 40:
                    app.message = 'I feel 'f"{drawMoodDict[nonType[0]]} and "f"{drawMoodDict[nonType[1]]}"
                    app.mood =[drawMoodDict[nonType[0]],drawMoodDict[nonType[1]]]
    def happyMood(app,canvas):
            w,h=app.width,app.height
            bodyCen =(app.ltSpot + app.rtSpot)//2
            if 'happy' in app.mood:
                #Eyes 
                r =8
                canvas.create_oval(bodyCen-w//25 -r,h//3-r,bodyCen-w//25+r,h//3+r,
                    fill='white',outline='black',width=2)
                canvas.create_oval(bodyCen+w//25 -r,h//3-r,bodyCen+w//25+r,h//3+r,
                    fill='white',outline='black',width=2)
                r =6
                canvas.create_oval(bodyCen-w//25 -r,h//3-r, bodyCen-w//25+r,h//3+2+r,
                    fill= app.eyeC)
                canvas.create_oval(bodyCen+w//25 -r,h//3-r,bodyCen+w//25+r,h//3+2+r,
                    fill= app.eyeC)
                #Mouth
                e,r =- 180,50
                canvas.create_arc(bodyCen-(r//5),(h//2)-80, bodyCen+(r//5),(h//2)+2*(r//5)-85,width=2,
                    style='pieslice',extent=e,fill='red',outline="red") 
    def sadMood(app,canvas):
        if 'sad' in app.mood:
            e,r = -180,50
            w,h=app.width,app.height
            bodyCen =(app.ltSpot + app.rtSpot)//2 
            #Eyes
            e,r=-180,8
            canvas.create_arc(bodyCen-(r//10)-10,(h//2)-90, bodyCen-(r//10)-30,(h//2)+2*(r//5)-110,width=2,
                style='arc',extent=e,fill='black',outline="black") 
            canvas.create_arc(bodyCen-(r//10)+10,(h//2)-90, bodyCen+(r//10)+30,(h//2)+2*(r//5)-110,width=2,
                style='arc',extent=e,fill='black',outline="black") 
            #Mouth
            if 'hungry' not in app.mood:
                canvas.create_line(bodyCen-10,(h//2)-70,bodyCen+10, (h//2)-70,fill='red',width=2)
    def dirtyMood(app,canvas):
        w,h=app.width,app.height
        bodyCen =(app.ltSpot + app.rtSpot)//2 
        if 'unclean' in app.mood:
            canvas.create_oval(bodyCen+20,h//2-70,bodyCen+30,h//2-80,fill='brown',outline='brown')
            canvas.create_oval(bodyCen +15,h//2-68,bodyCen+18,h//2-70,fill='brown',outline='brown')
            if 'sad' not  in app.mood:
            #Eyes
                r =8
                canvas.create_oval(bodyCen-w//25 -r,h//3-r,bodyCen-w//25+r,h//3+r,
                    fill='white',outline='black',width=2)
                canvas.create_oval(bodyCen+w//25 -r,h//3-r,bodyCen+w//25+r,h//3+r,
                    fill='white',outline='black',width=2)
                r =6
                canvas.create_oval(bodyCen-w//25 -r,h//3-r, bodyCen-w//25+r,h//3+2+r,
                    fill= app.eyeC)
                canvas.create_oval(bodyCen+w//25 -r,h//3-r,bodyCen+w//25+r,h//3+2+r,
                    fill= app.eyeC)
            #Mouth
            if 'hungry' not in app.mood:
                canvas.create_line(bodyCen-10,(h//2)-70,bodyCen+10, (h//2)-70,fill='red',width=2)
    def hungryMood(app,canvas):
        w,h=app.width,app.height
        bodyCen =(app.ltSpot + app.rtSpot)//2 
        if 'hungry' in app.mood:
            if 'sad' not  in app.mood:
                 #Eyes
                r =8
                canvas.create_oval(bodyCen-w//25 -r,h//3-r,bodyCen-w//25+r,h//3+r,
                    fill='white',outline='black',width=2)
                canvas.create_oval(bodyCen+w//25 -r,h//3-r,bodyCen+w//25+r,h//3+r,
                    fill='white',outline='black',width=2)
                r =6
                canvas.create_oval(bodyCen-w//25 -r,h//3-r, bodyCen-w//25+r,h//3+2+r,
                    fill= app.eyeC)
                canvas.create_oval(bodyCen+w//25 -r,h//3-r,bodyCen+w//25+r,h//3+2+r,
                    fill= app.eyeC)
            #Mouth
            e,r =- 180,50
            w,h=app.width,app.height
            bodyCen =(app.ltSpot + app.rtSpot)//2
            x0,x1, y0,y1 = bodyCen -(r//5), bodyCen-(r//10), (h//2)-70,(h//2)-73
            for l in range(4):
                canvas.create_line(x0,y0,x1+1,y1, fill= "red", width=3)    
                x0,x1,y0,y1=x1, x1+r//10,y1,y0              
    def drawMood(app,canvas):
        if 'happy' in app.mood:
            significantOther.happyMood(app,canvas)
        else:
            significantOther.sadMood(app,canvas)
            significantOther.hungryMood(app,canvas)
            significantOther.dirtyMood(app,canvas)
    def drawMessage(app,canvas):
        w,h=app.width,app.height
        bodyCen =(app.ltSpot + app.rtSpot)//2
        if  app.message != ''and app.breakUp == False:
            x = 20
            y = 40
            for circle in range(2):
                canvas.create_oval(bodyCen + w//10+ x,h//3-y,bodyCen+w//10+x+20,
                h//3-y-20,fill='white',outline='black',width=2)
                x = x + 20
                y = y + 40
            canvas.create_oval(bodyCen + w//10+ 40,10,bodyCen+w//10+200,
                100,fill='white',outline='black',width=2)
            canvas.create_text((bodyCen + w//10+ 60 + bodyCen+w//10+200)//2,
                (10+100)//2,text=app.message,fill='black',font='arial 12 bold')
    def currentlyWearing(app,canvas):
        app.curPants.drawPants(app,canvas)
        app.curPair.drawShoes(app,canvas)
        app.curDress.drawDress(app,canvas)
    def putOnClothes(app,item):
        if item in app.pairs:
            app.curPair = item
        elif item in app.pants:
            app.curPants =item
        else:
            app.curDress=item
    def wantsToBreakUp(app):
        if (app.hunger== 0 or app.assured == 0
        or app.clean == 0):
            return True
        return False
############
#Button Classes
class button:
    def __init__(self,app,name,rD,tD,color,status):
        self.width = app.width//10
        self.height= app.height//10
        self.name= name
        self.rD =rD -self.width
        self.lD =self.rD + self.width +self.width
        self.tD =tD
        self.bD =self.tD + self.height
        self.color =color
        self.status= status
    def mousePressed(self,app):
        if (app.cx > self.rD and app.cx < self.lD and 
            app.cy > self.tD and app.cy < self.bD):
            self.status = True
            return True
    def drawButton(self,canvas):
        if self.status == False:
            canvas.create_rectangle(self.rD,self.tD,self.lD,self.bD, 
                fill= self.color,outline = 'black', width=4)
            canvas.create_text((self.rD+self.lD)//2,(self.tD+self.bD)//2,
                text=self.name,fill= 'black', font="CookieMonster 30 bold")
class settingsButton(button):
    def __init__(self,app,name,rD,tD,color):
        self.name=name
        self.height= app.height//20
        self.space = app.height//10
        self.rD=rD 
        self.lD=self.rD+ app.width//8
        self.tD= tD
        self.bD=self.tD + self.height 
        self.color=color
    def drawSettingsButton(self,app,canvas):
        if self == app.type:
            canvas.create_rectangle(self.rD,self.tD,self.lD,self.bD,fill=self.color,
                outline='lime', width=3)
        elif self ==app.difficulty:
            canvas.create_rectangle(self.rD,self.tD,self.lD,self.bD,fill=self.color,
                outline='lime', width=3)
        else:
            app.outlineC = 'black'
            canvas.create_rectangle(self.rD,self.tD,self.lD,self.bD,fill=self.color,
                outline=app.outlineC, width=3)
        canvas.create_text((self.rD+self.lD)//2,(self.tD+self.bD)/2,
            text=self.name,fill='black', font="Arial 12 bold")   
class roomButton(button):
    def __init__(self,app,name,rD,tD,color, status):
        self.name=name
        self.height= app.height//25
        self.space = app.height//10
        self.rD=rD 
        self.lD=app.width//5
        self.tD= tD
        self.bD=self.tD + self.height 
        self.color=color
        self.status=status
    def drawRoomButton(self,app,canvas):
        canvas.create_rectangle(self.rD,self.tD,self.lD,self.bD,fill=self.color,
            outline='black')
        canvas.create_text((self.rD+self.lD)//2,(self.tD+self.bD)/2,
            text=self.name,fill='black', )
###########
#Task Classes
#Job Task
class container:
    def __init__(self,app,color,x0,x1,y0,y1):
        self.color= color
        self.x0=x0
        self.x1=x1
        self.y0=y0
        self.y1=y1
    def getColor(self):
        return self.color
    def mouseDragged(self,app,event):
        if (app.xBall > self.x0 and app.xBall < self.x1 and app.yBall > self.y0 
        and app.yBall<self.y1):
            return True
    def drawContainer(self,app,canvas):
        canvas.create_rectangle(self.x0,self.y0,self.x1,self.y1,fill=self.color)
#Store Task
class store(significantOther):
    def __init__(self,app):
        w,h= app.width,app.height
        self.inStock =[]
        self.clothesCost=dict()
    def getStoreInventory(self):
        return self.inStock
    def getCost(self,clothes):
        c = self.clothesCost[clothes]
        c = c[1:]
        c= int(c)
        return c
    def addInStock(self,clothes,cost):
        self.inStock.append(clothes)
        self.clothesCost[clothes]=cost
    def boughtClothes(self,clothes):
        self.inStock.remove(clothes)
    def drawStoreItem(self,app,canvas):
        name, color =self.getNameandColor()
        if self in app.theStore.inStock:
            canvas.create_rectangle(self.x0,self.y0,self.x0+50,self.y0+50,fill=color,outline='black',width=3)
            canvas.create_text((self.x0+self.x0+50)//2,(self.y0+self.y0+50)//2,
                text=f"{color}\n "f"{name}\n"f"${app.theStore.getCost(self)}",fill='black', justify ='center') 
    def mousePressed(self,app,event):
        app.cx,app.cy= event.x,event.y
        if (app.cx > self.x0 and app.cx < self.x0+50 and 
            app.cy > self.y0 and app.cy < self.y0+50):
            return True
#Closet Task
class myCloset(significantOther):
    def __init__(self):
        self.inCloset=[]
    def getNameandColor(self):
        return self.name,self.color
    def addClothes(self,clothes):
        self.inCloset.append(clothes)
    def drawClosetItem(self,app,canvas):
        name,color =self.getNameandColor()
        if self in app.currCloset.inCloset:
            if self == app.curPair or self == app.curPants or self==app.curDress:
                canvas.create_rectangle(self.x0,self.y0,self.x0+50,self.y0+50,
                    fill='magenta', outline="lime",width=4)
            else:
                backG=self.color  
                if self.color =='black':
                    backG = 'gray18'
                canvas.create_rectangle(self.x0,self.y0,self.x0+50,self.y0+50,
                    fill=backG, outline='black')
            canvas.create_text((self.x0+self.x0+50)//2,(self.y0+self.y0+50)//2,
                text=f"{self.color}\n"f"{self.name}",fill='black', justify='center')
    def mousePressed(self,app,event):
        app.cx,app.cy= event.x,event.y
        if (app.cx > self.x0 and app.cx < self.x0+50 and 
            app.cy > self.y0 and app.cy < self.y0+50):
            return True
class shoes(myCloset,store):
    def __init__(self,app,color,x0,y0):
        self.name="shoes"
        self.color = color
        self.x0,self.y0 =x0,y0
    def drawShoes(self,app,canvas):
        hh =app.hemHeight
        #L foot
        canvas.create_oval(app.lbSpot+10,hh+70,app.lbSpot+60,hh+85,fill=self.color)
        #R foot
        canvas.create_oval(app.rbSpot-10,hh+70,app.rbSpot-60,hh+85,fill=self.color)    
class pants(myCloset,store):
    def __init__(self,app,color,x0,y0):
        self.name= "pants"
        self.color = color
        self.x0,self.y0 =x0,y0
    def drawPants(self,app,canvas):
        hh =app.hemHeight
        #L Leg
        canvas.create_rectangle(app.lbSpot+60,hh,app.lbSpot+40,hh+75,
            fill=self.color)
        #R Leg
        canvas.create_rectangle(app.rbSpot-60,hh,app.rbSpot-40,hh+75,
            fill=self.color)         
class dress(myCloset,store):
    def __init__(self,app,color,x0,y0,):
        self.name="dress"
        self.color = color
        self.x0,self.y0 =x0,y0
    def drawDress(self, app,canvas):
        h = app.height
        nh,hh =app.neckHeight,app.hemHeight
        #L arm
        canvas.create_line(app.lbSpot-20,h//2+5,(app.ltSpot),nh+30,
        fill=self.color,width=10)
        #R arm
        canvas.create_line(app.rbSpot+20,h//2+5,(app.rtSpot),nh+30,
        fill=self.color,width=10)
        #Body
        canvas.create_polygon(app.ltSpot,nh,app.lbSpot,hh,app.rbSpot,
            hh,app.rtSpot,nh,fill=self.color)
###############################################
#####GAME FUNCTIONS############################
###############################################
#Game Functions 
#Sets up game difficulty
def gameDifficulty(app):
    if app.difficulty == app.eDiffB:
        app.timerDelay = 5000
    elif app.difficulty == app.mDiffB:
        app.timerDelay = 3000
    else:
        app.timerDelay = 1000
#Asks user for pref
def getSOPreferences(app):
        app.name=app.getUserInput("Put preferred name here then press enter: ")
        if app.name == '' or app.name ==None:
            app.name = "Sam"
        app.hKey=app.getUserInput("Put number for hair color here then press enter:")
        if app.hKey not in app.hairOptions:
            app.hKey = "3"
        app.eKey=app.getUserInput("Put number for eye color then press enter: ")
        if app.eKey not in app.eyeOptions:
            app.eKey = "2"
        app.sKey=app.getUserInput("Put number for skin color then press enter:")
        if app.sKey not in app.skinOptions:
            app.sKey = "1"
        app.hairC = app.hairOptions[app.hKey]
        app.eyeC = app.eyeOptions[app.eKey] 
        app.skinC = app.skinOptions[app.sKey] 
#Randomizes prefs dictionaries for combo
def randomPref(app):
    a,b,c = random.randint(1,5),random.randint(1,5),random.randint(1,5)
    app.hairC = app.hairOptions[str(a)]
    app.eyeC =app.eyeOptions[str(b)]
    app.skinC = app.skinOptions[str(c)]
#Updates Status
def startLife(app):
    app.assured = app.assured- 2
    if app.cleanTaskActive == False:
        app.clean = app.clean - 2
    app.hunger= app.hunger- 2
    significantOther.regulateMoodAndMessage(app)
#Calculate score
def calcScore(app):
    if app.breakUp == False:
        if app.hours == 12:
            app.hours = 0
            app.score = app.score+1
        app.hours= app.hours+1
#Changes room for when a button is pressed
def roomChange(currRoom,app):
    app.Shopping = False
    app.wardrobeChange=False
    for room in app.roomDict:
        if room == currRoom:
            app.roomDict[room]=True
        elif app.roomDict[room]==False:
            continue
        else:
            app.roomDict[room]=False
#######################
#Task Functions
#Cleaning Task
def cleaningTask(app,spot):
    app.spots[spot]= (-20,-20),app.skinC
    app.howClean = app.howClean - 1
    if allSpotsRemoved(app)==True:
        app.cleaned = True
        significantOther.cleanSO(app)
def makeSpotsList(app):
    app.howClean = 10 - app.clean//10
    if app.howClean >= 90:
        app.message='Im already clean'
        app.cleanTaskActive = False
    else:
        for dirtSpot in range(0,app.howClean):
            app.spots[dirtSpot] = (app.potentialDirtSpot[dirtSpot],app.dirtC)
def allSpotsRemoved(app):
    for dirtSpot in app.spots:
        (x,y),color = app.spots[dirtSpot]
        if color == app.skinC:
            continue  
        else:
            return False
    return True
#Job task
def sortedBall(app,color):
    if app.ballColor ==color:
        return True
    return False
#Functions for Store 
def enoughMoney(app,item):
    if app.money == 0:
        return False
    if app.money>= app.theStore.getCost(item):
        app.money= app.money - app.theStore.getCost(item)
        return True
    return False
#Functions for Closet
def accordColorTheory(app,item):
    doNotMatch={("red","green"),("orange",'blue'),('purple','yellow'),
        ('pink,brown')}
    name,color=item.getNameandColor()
    nameP,colorP=app.curPair.getNameandColor()
    namePn,colorPn =app.curPants.getNameandColor()
    nameD,colorD = app.curDress.getNameandColor()
    for comp in doNotMatch:
        if color in comp and (colorP in comp or colorPn in comp or colorD in comp) :
            app.gameMessage="These colors wont look \n good together"
            return False
    return True
#From Cmu Website: https://www.cs.cmu.edu/~112/notes/notes-strings.html#basicFileIO
def readFile(path):
    with open(path, "rt") as f:
        return f.read()
def writeFile(path, contents):
    with open(path, "wt") as f:
        f.write(contents)
#Takes info from file and organizes it
def getHighScores(app):
    contentsRead = readFile("foo.txt")
    updateData = contentsRead 
    currGame = f"{app.name},"f"{app.score}"
    if currGame  not in updateData:
        updateData = contentsRead + '\n'+currGame
        writeFile('foo.txt',updateData)
    names =[]
    scores =[] 
    for line in updateData.split('\n'):
        x =0
        for word in line.split(','):
            if x == 1:
                scores.insert(1,word)
                x=0
                continue
            names.insert(1,word)
            x=x+1
    if len(scores) > 3:
        names =  names[0:4]
        scores = scores[0:4]
    return names,scores
###############################################
##### DRAW FUNCTIONS ##########################
###############################################
# Backgrounds/Screens 
# Builds Start Screen
def drawStartScreen(app,canvas):
    w,h = app.width,app.height
    #Background Color
    canvas.create_rectangle(0,0,w, h,fill = 'VioletRed1')
    canvas.create_rectangle(20,30,w-20,h//3, fill='pink')
     #Title
   
    canvas.create_text(w/2,h/6,justify='center',text = "My Mini \nSignificant Other.",fill = 'black', 
        font =  'CookieMonster 60 bold ' )    
#Instrcutions Screen
def drawInstructionsScreen(app,canvas):
    w,h = app.width,app.height
    canvas.create_rectangle(0,0,w,h,fill='teal')
    canvas.create_rectangle(w//20,h//20,w-w//20,h//20 + 75,fill='SeaGreen2')
    canvas.create_rectangle(w//20,h//20+100,w-w//20,h - h//6,fill='SeaGreen2')
    canvas.create_text(w//2,h//10,text="Instructions",fill='black',font="CookieMonster 50 bold")
    canvas.create_text(w//2, h//2,fill='black', font="arial 12",
    text="To keep your S.O. happy, you must moniter their stats: assurance, cleanliness, and hunger\n"
    "If any of the stats drop to zero, your S.O will break up with you!!\n"
    "\n - To improve their assurance score go to the living room by pressing -->\n"
    "and then press the heart button to say assuring words-->\n\n\n\n"
     "-To improve their clean score go to the bathroom by pressing-->\n"
    "and then press the soap bar to clean them -->\n\n\n\n"
    "-To improve their hunger score got to the kitchen by pressing-->\n"
    "and then press the watermelon to feed them-->\n\n\n\n"
    "-To buy clothes go to the store by pressing -->\n\n"
    "-To put on the clothes go to the closet by pressing -->\n\n"
    "- To earn coins go to you job by pressing--> ")
   #Living room  button example
    canvas.create_rectangle(w-w//16 - w//6,h//3-20,w-w//16,h//3 + h//25-20,fill="green",
        outline='black')
    canvas.create_text((w-w//16 - w//6 +w-w//16)//2,(h//3+h//3 + h//25)/2-20,
        fill='black', text='Living Room')
    #Heart example
    e = 180
    canvas.create_arc(w-w//3-20,h/3,w- w//3,
                    h//3+15,width=2,style='chord',extent=e,fill='red',
                    outline="red")
    canvas.create_arc(w-w//3,h//3 , w-w//3+20,h//3+15,width=2,
                style='chord',extent=e,fill='red',outline="red")
    canvas.create_polygon(w-w//3-20,h//3+8,
                                            w-w//3,h//3+8,
                                            w-w//3+20,h//3+8,
                                            w-w//3,h//3+30,fill='red',
                                outline='red')
    canvas.create_text((w-w//3),h//3+10, text="Reassure",
                font='arial 10')
    #bathroom  button example
    canvas.create_rectangle(w-w//16 - w//6,h//3+45,w-w//16,h//3 + h//25+45,fill="blue",
        outline='black')
    canvas.create_text((w-w//16 - w//6 +w-w//16)//2,(h//3+h//3 + h//25)/2+45,
        fill='black', text='Bathroom')
    #Soap example 
    canvas.create_oval(w-w//3-45,h//2-30,w- w//3,
                h//2-5 , fill='pink',outline='pink')
    canvas.create_text((w-w//3-45+w- w//3)//2,(h//2-30+h//2-5)//2,text="Clean", fill='black')
    #Kitchen button example
    canvas.create_rectangle(w-w//16 - w//6,h//3+110,w-w//16,h//3 + h//25+110,fill="yellow",
        outline='black')
    canvas.create_text((w-w//16 - w//6 +w-w//16)//2,(h//3+h//3 + h//25)/2+110,
        fill='black', text='Kicthen')
    #watermelon example 
    canvas.create_polygon(w//3+126,h//2+60,w//3 + 170,h//2+50,w//3+50+120,h//2+70,
                w//3+170,h//2+95, fill='red')
                #rind
    canvas.create_polygon(w//3+134,h//2+67,w//3+125,h//2+60,
                    w//3+170,h//2+40,w//3+170,h//2+60,fill='green')
    canvas.create_oval(w//3+148, h//2+70,w//3+153,h//2+80,fill='black',outline='black')
    canvas.create_oval(w//3+158, h//2+60,w//3+163,h//2+70,fill='black',outline='black')
    canvas.create_oval(w//3+158, h//2+76,w//3+163,h//2+86,fill='black',outline='black')
    canvas.create_text(w//3+155,h//2+70,fill='white',text='Feed',font='arial 14 bold')
    #Store button example
    canvas.create_rectangle(w-w//16 - w//6,h//3+180,w-w//16,h//3 + h//25+180,fill="tan",
        outline='black')
    canvas.create_text((w-w//16 - w//6 +w-w//16)//2,(h//3+h//3 + h//25)/2+180,
        fill='black', text='Store')
    #closet button example
    canvas.create_rectangle(w-w//16 - w//6,h//3+210,w-w//16,h//3 + h//25+210,fill="pink",
        outline='black')
    canvas.create_text((w-w//16 - w//6 +w-w//16)//2,(h//3+h//3 + h//25)/2+210,
        fill='black', text='Closet')
    #Job button example
    canvas.create_rectangle(w-w//16 - w//6,h//3+240,w-w//16,h//3 + h//25+240,fill="orange",
        outline='black')
    canvas.create_text((w-w//16 - w//6 +w-w//16)//2,(h//3+h//3 + h//25)/2+240,
        fill='black', text='Job')
    #Bottom text
    canvas.create_text(w//2,h-h//10,text="Click space bar to continue",fill='black',font="arial 30 bold")
 #SO Preferences Screen
def drawSOPrefScreen(app,canvas):
    w,h = app.width,app.height
    #Title
    canvas.create_rectangle(0,0,w,h,fill="purple4")
    canvas.create_text(w//2, h//8 -30,text="Design your S.O!", fill='white',
        font='CookieMonster 50 bold')
    ###
    #Step 1- Difficulty
    canvas.create_text(w//4+19, h//8+20,text="Step 1: Pick the difficulty of your S.O.")
    canvas.create_rectangle(w//10,h//8+40,w-w//10,h//8+100,fill='purple3')
    ###
    #Step 2 - Type 
    canvas.create_text(w//4+50, h//8+120,text="Step 2: What will their most important need be?")
    canvas.create_rectangle(w//10,h//8+140,w-w//10,h//8+200,fill='purple2')
    #Step 3- Looks
    canvas.create_text(w//4+24, h//8+220,text="Step 3: What does your S.O. look like? ")
    canvas.create_rectangle(w//10,h//8+240,w-w//10,h-h//20,fill='purple1')
    #Hair Options
    x0,x1,y0,y1= 100,150,h//8+280,h//8+300
    canvas.create_text((x0+x1)//2,h//8+260,text="Hair Colors")
    for key,val in app.hairOptions.items():
        canvas.create_rectangle(x0,y0,x1,y1,outline="darkSlateBlue", fill="SlateBlue1",width=2)
        canvas.create_text((x0+x1)//2,(y0+y1)//2,text=key)
        x0,x1= x0+50,x1+50
        canvas.create_rectangle(x0,y0,x1,y1,outline='darkSlateBlue',fill="SlateBlue1",width=2)
        canvas.create_text((x0+x1)//2,(y0+y1)//2,text=val)
        x0,x1,y0,y1= x0-50,x1-50,y1,y1+20
    #Eye Options
    x0,x1,y0,y1= 250,300,h//8+280,h//8+300
    canvas.create_text((x0+x1)//2,h//8+260,text="Eye Colors")
    for key,val in app.eyeOptions.items():
        canvas.create_rectangle(x0,y0,x1,y1,outline="darkSlateBlue", fill="SlateBlue1",width=2)
        canvas.create_text((x0+x1)//2,(y0+y1)//2,text=key)
        x0,x1= x0+50,x1+50
        canvas.create_rectangle(x0,y0,x1,y1,outline="darkSlateBlue", fill="SlateBlue1",width=2)
        canvas.create_text((x0+x1)//2,(y0+y1)//2,text=val)
        x0,x1,y0,y1= x0-50,x1-50,y1,y1+20
    #Skin Color
    x0,x1,y0,y1= 400,450,h//8+280,h//8+300
    canvas.create_text((x0+x1)//2,h//8+260,text="Skin Colors")
    for key,val in app.skinOptions.items():
        canvas.create_rectangle(x0,y0,x1,y1,outline="darkSlateBlue", fill="SlateBlue1",width=2)
        canvas.create_text((x0+x1)//2,(y0+y1)//2,text=key)
        x0,x1= x0+50,x1+50
        canvas.create_rectangle(x0,y0,x1,y1,fill=val,outline="darkSlateBlue", width=2)
        x0,x1,y0,y1= x0-50,x1-50,y1,y1+20
    canvas.create_text(w//2,h-h//9,justify='center',
    text="Click Random Button\nfor random preferences\nor Choose Button to\n chose preferences")   
#Draws LivingRoom
def drawLivingRoom(app,canvas):
    w,h = app.width,app.height
     #Colors - Greens
    deepGreen = rgbString(24,95,17)
    pistachio = rgbString(141,216,134)
    appleGreen = rgbString(82,185,72)
    #Wall 
    canvas.create_rectangle(0,0, w,h,fill =pistachio)
    #Floor 
    canvas.create_rectangle(0,h//2, w, h,fill = "tan")
    #window
    wx = w//10
    wy = h//10
    canvas.create_rectangle(w//4, h//5,w//4 +wx, h//5 + wy, 
        fill = "CadetBlue1",outline = 'white', width = 2)
    canvas.create_rectangle(w//4, h//5+wy,w//4 + wx, h//5 + wy+ wy,
        fill ="CadetBlue1",outline= 'white', width = 2)
    canvas.create_rectangle(w//4+wx, h//5,w//4 +wx + wx, h//5 + wy, 
        fill = "CadetBlue1",outline = 'white', width = 2)
    canvas.create_rectangle(w//4 + wx, h//5+wy,w//4 + wx + wx, 
        h//5 + wy+ wy, fill = "CadetBlue1",outline= 'white', width = 2)
    #Curtains
    canvas.create_rectangle(w//4, h//5,w//4 + w//20, h//2,
        fill = appleGreen, outline = deepGreen, width = 3)
    canvas.create_rectangle(w//4 + wx + w//20,h//5,w//4 + wx + wx, h//2,
        fill = appleGreen, outline = deepGreen, width = 3) 
    canvas.create_polygon(w//4, h//5,w//4, h//5 + h//10,
        w//4 + 1, h//5 + h//10, w//4 + wx, h//5, fill = appleGreen,
        outline = deepGreen, width = 3)
    canvas.create_polygon(w//4 + wx,h//5,w//4 + wx + wx, h//5 + h//10,
        w//4 + wx + wx + 1, h//5 + h//10,w//4 + wx + wx,h//5,
        fill = appleGreen, outline = deepGreen, width = 3)
    #Couch
    canvas.create_rectangle(w//2, h//3,w//2+250,h//2 + 50, fill='green',
        outline ='dark green', width= 3)
    canvas.create_rectangle(w//2, h//2 - 45,w//2 + 50, h//2 + 50,
        outline ='dark green',width = 3)
    canvas.create_rectangle(w//2 + 250, h//2 - 45,w//2 + 200, h//2 + 50,
        outline ='dark green',width = 3)
    canvas.create_rectangle(w//2 + 50, h//2 - 10,w//2 + 200, h//2 + 50,
        outline = 'dark green',width = 3)
    #Rug 
    canvas.create_oval(w//2 - 100, h//2 + 100, w//2 + 300, h//2 + 150,
        fill =deepGreen)
    #Clock
    r = 25
    canvas.create_oval(w//2 + 250 -r,h//6 - r,w//2 + 250 + r, h//6 + r,
        fill = "white",outline = deepGreen, width = 3)
    #Clock hands - may have them move as an extra feature
    canvas.create_line(w//2 + 250,h//6, w//2 + 260, h//6, 
        fill = deepGreen, width = 4)
    canvas.create_line(w//2 + 250,h//6 -2,w//2 + 250, h//6 + 20,
        fill = deepGreen,width = 4)   
 #Draws Bathroom
def drawBatthroom(app,canvas):
    w,h = app.width,app.height
    #Colors
    midnightBlue = rgbString(15,52,178)
    clearBlue = rgbString(62,102,236)
    skyBlue = rgbString(60,165,230)
    aqua = rgbString(68,204,226)
    gold = rgbString(243,196,56)
    #Walls
    canvas.create_rectangle(0,0,w,h,fill=skyBlue)
    #Floors
    canvas.create_rectangle(0,h//2+40,w,h,fill=clearBlue)
    fx, fy = w//10, h//10
    x0, y0,x1,y1 =0,h//2+40,fx,h
    for vtile in range(10):
        canvas.create_line(x0,y0,x1,y1, fill = 'white', width = 5)
        x0, x1= x0 + fx, x1+ fx
    x0,y0,x1= 0, h//2+ 40, w
    for htile in range(5):
        canvas.create_line(x0,y0,x1,y0, fill = 'white', width = 5)
        y0= y0 + fy
    #Tub
    canvas.create_rectangle(w/20+30,h//3+30,w//20+60,h//2+60,fill =gold,
        outline=gold)
    canvas.create_rectangle(w/2-30,h//3+30,w//2-60, h//2+60, fill =gold,
        outline=gold)
    canvas.create_oval(w//20,h//3,w//2,h//2 +40, fill='white')
    canvas.create_rectangle(w//20,h//3+20,w//20 + 30,h//3+64,fill='white')
    canvas.create_rectangle(w//2-40, h//3+20,w//2,h//3 + 64, fill ='white')
    canvas.create_oval(w//20,h//3, w//2,h//3+40, fill = "gray", 
        outline = "light gray", width = 5)
    #Mirror 
    canvas.create_oval(w-w//3, h//10,w - w//5, h//10 + h//6, fill='light gray',
        outline='light gray')
    canvas.create_rectangle(w-w//3,h//10+h//12,w-w//5,h//10+h//6,
        fill='lightgray',
        outline='light gray')
    #Sink
    canvas.create_rectangle(w-w//3,h//10+h//5,w-w//5,h//2+60,fill='tan',
        outline='tan')
    canvas.create_rectangle(w-w//3-w//14,h//10+h//6,w-w//5+w//14,h//10+h//4,
        fill='white',outline='white' )
    canvas.create_rectangle(w-w//4 -30,h//10+h//6 -10,w-w//4+5,h//10+h//6,
        fill=gold,outline=gold)
    #Rug by Tub
    rx0,rx1,ry0,ry1,x = w//20, w//2,h//2 + 100,h//2 + 200, 1
    color = midnightBlue
    for rect in range(3):
        if x == 0:
            x = 1
            color = aqua
        else: 
            x = 0
            color = midnightBlue
        canvas.create_rectangle(rx0,ry0,rx1,ry1, fill = color, 
            outline = midnightBlue)
    #rx0,rx1,ry0,ry1 =rx0+10,rx1-10,ry0+10,ry1-10
    #Painting
    canvas.create_rectangle(w//6,h//10,w//3, h//10 + h//7, fill="lightblue")
    #IMPORT IMAGE
    canvas.create_rectangle(w//6,h//10,w//3,h//10+h//7, outline=gold, width=5)     
#Draws Kitchen
def drawKitchen(app,canvas):
    w,h = app.width,app.height
    #Colors
    lightYellow = rgbString(255,244,148)
    deepYellow = rgbString(252,227,20)
    brownishYellow = rgbString(202,191,57)
    #Wall
    canvas.create_rectangle(0,0,w,h,fill= brownishYellow)
    #Floor
    canvas.create_rectangle(0,h//2 + 40, w, h,fill =lightYellow)
    #Upper Cabinents
    cx = w//4
    x0,y0,x1,y1=0,h//10,w//4,h//4
    for section in range(4):
        canvas.create_rectangle(x0,y0,x1,y1,fill='brown',outline ="tan", 
            width = 3)
        canvas.create_rectangle(x0 + 5,h//6 - 20,x0 + 10,h//6+20,fill="tan")
        x0,x1 = x0+cx,x1+cx
    #Lower Cabinents
    cx = w//4
    x0,y0,x1,y1=0,h//2 - 30,w//4,h//2+50
    for section in range(2):
        canvas.create_rectangle(x0,y0,x1,y0-15,fill='brown',outline='tan')
        canvas.create_rectangle(x0,y0,x1,y1,fill='brown',outline ="tan", 
            width = 3)
        canvas.create_rectangle(x0+5,h//2 - 20,x0 + 10,h//2+20,fill="tan")
        x0,x1 = x0+cx,x1+cx
    #Fridge
    canvas.create_rectangle(w - w//4,h//4,w,h//2+50,fill=deepYellow,
        outline='black',width= 2 )
    canvas.create_rectangle(w-w//4+10,h//3,w-w//4+20,h//3 + 40, fill='gray')
    #Stove
    canvas.create_rectangle(w//2,h//3+40,w//2+w//4,h//2+50,fill='gray')
    canvas.create_rectangle(w//2 +20,h//3+60,w//2+w//4-20,h//2+20,
        fill='black')
    canvas.create_rectangle(w//2,h//3+20,w//2 + w//4,h//3 + 40,fill='gray')
    sx,sy= w//2 + w//25, h//3 + h//20
    r = 5
    for dial in range(4):
        canvas.create_oval(sx -r, sy-r,sx+r,sy+r, fill="black")
        sx = sx + w//18 
#Draw Closet
def drawCloset(app,canvas):
    w,h = app.width,app.height
    #Wall
    canvas.create_rectangle(0,0,app.width, app.height, fill='pink')
    app.pairZero.drawClosetItem(app,canvas)
    app.pairOne.drawClosetItem(app,canvas) 
    app.pairTwo.drawClosetItem(app,canvas)  
    app.pairThree.drawClosetItem(app,canvas) 
    app.pairFour.drawClosetItem(app,canvas) 
    app.pairFive.drawClosetItem(app,canvas)
    app.pantsZero.drawClosetItem(app,canvas)  
    app.pantsOne.drawClosetItem(app,canvas) 
    app.pantsTwo.drawClosetItem(app,canvas) 
    app.pantsThree.drawClosetItem(app,canvas)
    app.pantsFour.drawClosetItem(app,canvas)
    app.pantsFive.drawClosetItem(app,canvas)
    app.dressZero.drawClosetItem(app,canvas)
    app.dressOne.drawClosetItem(app,canvas) 
    app.dressTwo.drawClosetItem(app,canvas) 
    app.dressThree.drawClosetItem(app,canvas) 
    app.dressFour.drawClosetItem(app,canvas) 
    app.dressFive.drawClosetItem(app,canvas)
    canvas.create_text(w//2,h-h//6,text="Click to put on outfit",fill='black')
#Draws Store
def drawStore(app,canvas):
    w,h = app.width,app.height
    canvas.create_rectangle(0,0,w,h, fill='tan')
    canvas.create_text(325,h//12,text="Kimchee's Boutique",fill='black',font="arial 30 bold")
    app.pairOne.drawStoreItem(app,canvas) 
    app.pairTwo.drawStoreItem(app,canvas)  
    app.pairThree.drawStoreItem(app,canvas) 
    app.pairFour.drawStoreItem(app,canvas) 
    app.pairFive.drawStoreItem(app,canvas)  
    app.pantsOne.drawStoreItem(app,canvas) 
    app.pantsTwo.drawStoreItem(app,canvas) 
    app.pantsThree.drawStoreItem(app,canvas,)
    app.pantsFour.drawStoreItem(app,canvas,)
    app.pantsFive.drawStoreItem(app,canvas)
    app.dressOne.drawStoreItem(app,canvas) 
    app.dressTwo.drawStoreItem(app,canvas) 
    app.dressThree.drawStoreItem(app,canvas) 
    app.dressFour.drawStoreItem(app,canvas) 
    app.dressFive.drawStoreItem(app,canvas) 
    canvas.create_text(w//2,h//8,text="Click the item to buy",fill='black')      
#Draws Job
def drawJob(app,canvas):
    w,h = app.width,app.height
    canvas.create_rectangle(0,0,w,h, fill='orange')
    #factory
    canvas.create_rectangle(w//2-w//6, 20, w//2+w//3,h-100, fill='gray')
    canvas.create_text((w//2+w//11), 40, text = "Welcome to the Ball Factory", 
        fill = "black", font="arial 20 bold")
    if app.startJob == True:
        #Instructions for Job Task
        canvas.create_text(w//2+ w//11,h//7,text="Drag the Balls to the right\n container to earn money",
            fill='black',font='arial 20 bold')
#Draws Break Up
def drawBreakUp(app,canvas):
    w,h = app.width,app.height
    canvas.create_rectangle(0,0,w, h, fill = "MediumOrchid1")
    canvas.create_text(w//2,h//3,justify="center",text="The relationship with "f"{app.name} is over!"
        "\n Your relationship lasted: "f"{app.score} days\n Press r to restart", font=" Arial 30 bold",fill='black')
    canvas.create_rectangle(w//2-w//5, h//2-h//20, w//2+w//5,h//2, fill='pink')
    canvas.create_text(w//2, h//2-h//40,fill='black',text='Recent Games')
   #Getting and writing names and scores
    names,scores= getHighScores(app)
    x0,x1,y0,y1 = w//2 - w//5,w//2,h//2,h//2+h//20
    for name in names:
        canvas.create_rectangle(x0,y0,x1,y1, fill ='pink')
        canvas.create_text((x0+x1)//2,(y0+y1)//2, text=name,fill='black')
        y0,y1 = y1,y1+h//20
    x0,x1,y0,y1= w//2 +w//5,w//2,h//2,h//2+h//20
    for score in scores:
        canvas.create_rectangle(x0,y0,x1,y1, fill ='pink')
        canvas.create_text((x0+x1)//2,(y0+y1)//2, text=score, fill='black')
        y0,y1 = y1,y1+h//20  
#Draw Score
def drawScoreBoard(app,canvas):
    w,h = app.width,app.height
    canvas.create_rectangle(w//2,h-h//7,w//2 +150 ,h-20, fill ='plum1')
    canvas.create_rectangle(w//2+5,h-h//7+20,w//2 +145 ,h-25, fill ='plum3')
    canvas.create_text(w//2+25,(h-h//7)+7, text= 'Score: ',fill='black')
    canvas.create_text((w//2+5+w//2 +145 )//2,(h-h//7+20+h-25)//2, text= f'{app.score} days ',fill='black')
#Takes all Screen and Draws them
def drawBackgrounds(app,canvas):
    if app.startButtonPressed == False:
        drawStartScreen(app,canvas)
    else:  
        if app.readyButtonPressed == False:
            if app.instructions == False:
                drawInstructionsScreen(app,canvas)
            else:
                drawSOPrefScreen(app,canvas)
        else:
            #Draws Living Room
                if app.roomDict['Living Room'] == True:
                    drawLivingRoom(app,canvas)
            #Draws Bathroom  
                if app.roomDict['Bathroom'] == True:
                    drawBatthroom(app,canvas)
               #Draws Kitchen
                if app.roomDict['Kitchen'] == True:     
                    drawKitchen(app,canvas)
                #Draws Closet
                if app.roomDict['Closet'] == True:
                    drawCloset(app,canvas)
                #Draws Strore
                if app.roomDict['Store'] == True:
                    drawStore(app,canvas)
                #Draws Job
                if app.roomDict['Job'] == True:
                   drawJob(app,canvas)
               #Draws Breakup Screen
                if app.breakUp == True :
                    drawBreakUp(app,canvas)                 
###############
# Background Items 
def drawTasks(app,canvas):
    w,h=app.width,app.height
    if app.feedTaskActive == True:
        #Melon
        canvas.create_polygon(app.wMelPosX+5,app.wMelPosY-40,
            app.wMelPosX-50,app.wMelPosY-20,
            app.wMelPosX+10,app.wMelPosY+21,
            app.wMelPosX+10,app.wMelPosY+20, fill='red')
        #rind
        canvas.create_polygon(app.wMelPosX+5,app.wMelPosY-40,
            app.wMelPosX-50,app.wMelPosY-20,
            app.wMelPosX-60,app.wMelPosY-30,
            app.wMelPosX+5,app.wMelPosY-55,fill='green')
        #Seeds
        canvas.create_oval(app.wMelPosX+5, app.wMelPosY+5,app.wMelPosX,
            app.wMelPosY-5,fill='black',outline='black')
        canvas.create_oval(app.wMelPosX, app.wMelPosY-15,app.wMelPosX-5,
            app.wMelPosY-25,fill='black',outline='black')
        canvas.create_oval(app.wMelPosX-30, app.wMelPosY-15,app.wMelPosX-25,
            app.wMelPosY-25,fill='black',outline='black')
        canvas.create_text(app.wMelPosX-20,app.wMelPosY-25, text="Drag me", 
            fill='white', font='arial 12 bold')
    if app.cleanTaskActive == True:    
        #Skin
        canvas.create_rectangle(w//2 -w//5, h//2-h//4,w//2+w//4, h//2+h//4, 
            fill = app.skinC,outline='black', width= 3)
        #Dirt
        for spot in app.spots:
            (cx,cy),color = app.spots[spot]
            canvas.create_oval(cx-30,cy-30,cx+30,cy+30,fill=color,
                outline=color)
        #Instructions
        x =(w//2 -w//5 + w//2+w//4)//2
        y = h//2- h//5
        canvas.create_text(x,y,text="Click on dirt to clean!",fill="black",font="arial 20 bold")
    if app.startJob==True:
        #Containers
        app.redCon.drawContainer(app,canvas)
        app.yellowCon.drawContainer(app,canvas)
        app.greenCon.drawContainer(app,canvas)
        app.blueCon.drawContainer(app,canvas)
        app.purpleCon.drawContainer(app,canvas)
        app.pinkCon.drawContainer(app,canvas)
        #Ball
        canvas.create_oval(app.xBall - 20, app.yBall -20, app.xBall + 20, 
            app.yBall + 20, fill = app.ballColor)  
def drawStatusBar(app, canvas):
    w,h = app.width,app.height
    if (app.startButtonPressed == True and app.readyButtonPressed ==True 
    and app.breakUp == False):
        #Background of scale
        canvas.create_rectangle(0, 0, w//4,h,fill = 'gray') 
        x0 = w//20 
        aStat =w//20+100 - (100-app.assured)
        cStat =w//20+100 - (100-app.clean)
        hStat =w//20+100 - (100-app.hunger)
        #Assurance Bar
        canvas.create_text((x0 +w//20+100)//2,(h//5 - 20)//2,
            text='Assurance')
        canvas.create_rectangle(x0,h//10,w//20+100,h//8,
            fill="black",outline='black',width=3)
        canvas.create_rectangle(x0,h//10,aStat,h//8,
            fill="green",outline='black',width=3)
        #Clean Bar
        canvas.create_text(((x0 +w//20+100)//2),(h//5+h//10+h//8-30)//2,
            text='Clean')
        canvas.create_rectangle(x0,h//10 + h//10,w//20+100,h//10 +h//8,
            fill="black",outline='black',width=3)
        canvas.create_rectangle(x0,h//10+h//10,cStat,h//10+h//8,
            fill="blue",outline='black',width=3)
        #Hunger Bar
        canvas.create_text(((x0 +w//20+100)//2),(h//5+h//10+h//5+h//8-30)//2,
            text='Hunger')
        canvas.create_rectangle(x0,h//5+h//10,w//20+100,h//5+h//8,
            fill="black",outline='black',width=3)
        canvas.create_rectangle(x0,h//5+h//10,hStat,h//5+h//8,
            fill="yellow",outline='black',width=3)
        #Money Status
        canvas.create_text((x0 + w//5)//2, h//5+h//8+h//10, fill = 'yellow', 
        text = "COINS: $ "f"{app.money}")  
        drawScoreBoard(app,canvas)    
def drawGameButton(app,canvas):
    if app.startButtonPressed == False:
        app.startB.drawButton(canvas)
    else:
        if app.readyButtonPressed == False and app.instructions ==True :
            app.randB.drawButton(canvas)
            app.chooseB.drawButton(canvas)
        else:
            if app.breakUp == False and app.instructions ==True:
                app.breakUpB.drawButton(canvas)
def drawTaskButton(app,canvas):
    w,h=app.width,app.height
    if (app.startButtonPressed == True and app.readyButtonPressed ==True 
    and app.breakUp == False):
        #Assure Task - Heart
        if app.roomDict['Living Room'] == True:
            e = 180
            canvas.create_arc(w//3,h-h//8, w//3+w//20,
                    h-h//15,width=2,style='chord',extent=e,fill='red',
                    outline="red")
            canvas.create_arc(w//3+w//20,h-h//8, w//3+w//10,h-h//15,width=2,
                style='chord',extent=e,fill='red',outline="red")
            canvas.create_polygon(w//3,h-h//10.6,w//3+w//20,h-h//10.6,
                                w//3+w//10,h-h/10.6,w//3+w//20,h - 20,fill='red',
                                outline='red')
            canvas.create_text((w//3+w//3+w//10)//2,h-h//12,text="Reassure",
                font='arial 10')
        ####################################
        #Clean Task - Soap
        if app.roomDict['Bathroom'] == True:
            canvas.create_oval(w//3,h-h//10, w//3+w//10,
                h-h//18, fill='pink',outline='pink')
            canvas.create_text(w//3+w//20,h-h//12,text="Clean", fill='black')
        #Hunger Task - Watermelon
        if app.roomDict['Kitchen'] == True:
            #Watermelon
                canvas.create_polygon(w//3+6,h-50,w//3 + 50,h-60,w//3+50,h-40,
                w//3+50,h-15, fill='red')
                #rind
                canvas.create_polygon(w//3+6,h-50,w//3-2,h-60,
                    w//3+50,h-80,w//3+50,h-60,fill='green')
                canvas.create_oval(w//3+25, h-h//10+12,w//3+30,h-h//10+22,fill='black',outline='black')
                canvas.create_oval(w//3+40, h-h//10+2,w//3+45,h-h//10+12,fill='black',outline='black')
                canvas.create_oval(w//3+40, h-h//10+18,w//3+45,h-h//10+28,fill='black',outline='black')
                canvas.create_text(w//3+25,h-h//11,fill='white',text='Feed',font='arial 14 bold')
        #Job Task - Start Job
        if app.roomDict['Job'] == True:
            canvas.create_rectangle(w//3,h-h//8 ,w//3+w//10,h-h//25,fill="white",
                outline='black',width=2)
            canvas.create_text((w//3+w//3+w//10)//2,(h-h//8+h-h//25)//2,
                text="Start\nJob",fill='black')
def drawSettingsButton(app,canvas):
    if (app.startButtonPressed == True and app.readyButtonPressed ==False and app.instructions ==True):
        app.eDiffB.drawSettingsButton(app,canvas)
        app.mDiffB.drawSettingsButton(app,canvas)
        app.hDiffB.drawSettingsButton(app,canvas)
        app.nTypeB.drawSettingsButton(app,canvas)
        app.hTypeB.drawSettingsButton(app,canvas)
        app.cTypeB.drawSettingsButton(app,canvas)
def drawRoomButtons(app,canvas):
    if (app.startButtonPressed == True and app.readyButtonPressed ==True 
    and app.breakUp == False):
        app.livRoomB.drawRoomButton(app,canvas)
        app.bathroomB.drawRoomButton(app,canvas)
        app.kitchenB.drawRoomButton(app,canvas)
        app.jobB.drawRoomButton(app,canvas)
        app.closB.drawRoomButton(app,canvas)
        app.storeB.drawRoomButton(app,canvas)         
def drawGameMessage(app,canvas):
    w,h=app.width,app.height
    if app.gameMessage != "" and app.breakUp == False:
        canvas.create_rectangle(w//3,h//10,w,h//3,fill="white")
        canvas.create_text((w//3+w)//2,(h//10+h//3)//2,text=app.gameMessage,fill='black')
##################
#Main Drawing Function
def redrawAll(app, canvas):
    drawBackgrounds(app,canvas)
    significantOther.drawSO(app,canvas)
    drawStatusBar(app,canvas)
    drawTasks(app,canvas)
    drawTaskButton(app,canvas)
    drawRoomButtons(app,canvas)
    drawSettingsButton(app,canvas)
    drawGameMessage(app,canvas)
    drawGameButton(app,canvas)
    #print(f"sudo '{sys.executable}' -m pip install pillow")
    #print(f"sudo '{sys.executable}' -m pip install requests")
runApp(width=600, height=600)






 

