Pion production in neut 5.1.4.2 is completely out-of-date. It's better to use neut 5.3.2
* neut 5.1.4.2: TN 108, TN 113
  * use Rein-Segnal model with MARES = 1.21, Bkground scale = 1, using NRtype =1
* neut 5.3.2: TN 192, 193, 197
  * use GS model with MARES = 0.95 and background scale = 1.3

In the simulation used, card 5.1.4.2 is used, so basically defaul of neut 5.3.2
card infor: https://github.com/cvson/neut/blob/master/cards/common/common_card_info/neut532.txt
for pion production
  * NECARD : IFF = 1
  * NECARD : NRTYPE = 0
  * NECARD : CA5 =  1.00999999
  * NECARD : BGSCL =  1.29999995