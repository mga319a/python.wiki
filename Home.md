Welcome to the python wiki!
numbers=[1,2,3,4,5]

for num in numbers:
    print(num)


#==========================
print("\n\n")
menu=["炒飯","拉麺","餃子"]

for food in menu:
    print(food)
#=========================
menu={'炒飯':680,'拉麺':700}
for key,value in menu.items():
     print(key,value)


#=========================
numbers=[1,2,3,4,5]
numbers.sort(reverse=True)

for num in numbers:
    print(num)
#=======================
#15-3 enumarateとzip
print("\n")
meats=['豚肉','牛肉','鶏肉','羊肉','鴨肉','鶴肉','兎肉']
for i in range(len(meats)):
    print(i, meats[i])

meats=['豚肉','牛肉','鶏肉','羊肉','鴨肉','鶴肉','兎肉']
print('meats=',meats)

for cnt in range(len(meats)):
    print(cnt,meats[cnt])


for i,meat in enumerate(meats):
    print(i, meats)


print('\n')
meats1=list(enumerate(meats))
print('meats1 type=',type(meats1))
print(meats1)

meats2=dict(enumerate(meats))
print('meats2 type=',type(meats2))
print('meats2=',meats2)



#15-3======================
meats=['豚肉','牛肉','鶏肉','羊肉','鴨肉','鶴肉','兎肉']
vegetables=['ブロッコリー','レタス','人参','アボカド','大根','ねぎま','キャベツ']
for m,v in zip(meats,vegetables):
    print(m,v)


#=========================================================
print("\n")
for i in range(0,10,2):
    print(i, end=',')

#ワーク応用================================================
print("\n")
for i in  range(1,4):
  for j in range(1,4):
      result='{0}*{1}={2}'.format(j,i,j*i)
      print(result)
      
print("\n")      
heights=[170,180,165,171,170]
for i in range(len(heights)):
    print(i,heights[i])
    
    
print("\n")
for i,height in enumerate(heights):
    print(i,height)
