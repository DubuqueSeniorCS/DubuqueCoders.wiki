
instructions="\nIniating System\n\nE-Exit\nR-Code Red\nB-Code Blue\nQ-All Systems Normal\nM-All School Broadcast"
run = True
print (instructions)
while(run):
  Ans = input("\n: ")
  if(Ans=="E"):
    run=False
    break
  
  elif(Ans=="R"):
    print("R")
  elif(Ans=="B"):
    print("B")
  elif(Ans=="Q"):
    print("Q")
  elif(Ans=="M"):
    print("M")
  
  else:
    print("Error")
