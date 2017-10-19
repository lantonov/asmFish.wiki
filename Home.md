![asmFish logo](https://lh3.googleusercontent.com/c2n4UGDFbimr7EBnp_IUmpREDmwJtgrYKrf1kAmWhlhzyeor-PrXfiZVrNAQnkLhuLN8FC0TpoH2zvBzrWRnaKjICLh8zk8a5VQn8GemieQ3ndlH9pIFXf-ytIYNxDaoHBTiituMKhMeGV84Sx6uoN5XVB6Bd2vM_ADdnd512fu5eozIejz-EavbiPD3Y0404X5IBMrAcK7VKFyQsJKhVIA9g59gYFtGMt2ZIia25ocGTqmt5t7qvxGZiX5H1cZa6ZZUcbXnZnVyNy54ocykA_uvWI86RD_SOTHiTOdPNAtCoQ8SVwgzdDm4YJ0CKSUD6ACerWAASFRJ-LSCUyCP_MyhN6Y4y_CnyjtALvISxpYyu4mDk8WbpRJU3K6oi1_M9Xt5q5kB7HFh4xp_0sLBIEzinkPCMyCMLjDhBauqadxdfkudXG7uaoM6xuqavlYksD7EcDPdJEUSdnQH1jIwfH3Pv3y88vOJMcTIUyyBHHZYO4fLL5pMYBr2L6CMB6DtCC-Af0-UxVeTNhm2_74oDthpKE9n8YV_pZqCn8eKzWtuTmRoTfvqKkUbHorookJjv_fLsTIBdCzzXnDA33iBtZQ12cgCVwVvzla2LWBkpA=w1223-h490-no)

Welcome to the project of translating Stockfish in assembly language!

Besides the three cpu capabilities (base, bmi2, popcnt), this project comes in two flavours
  * asmFish: trim off the cruft in official stockfish and make a lean and mean chess engine
  * pedantFish: match bench signature of official stockfish to catch search/eval bugs more easily.

The newest executables can be found in the master branch while executables from older versions are in branch "executables".
The source files can be found in the asmFish folder on the master branch.
* run fasm on asmFishW_base[_popcnt,_bmi2].asm to produce executables for windows
* run fasm on asmFishL_base[_popcnt,_bmi2].asm to produce executables for linux
For more information on this project see the asmFish/asmReadMe.txt.
Run make.bat to automatically assemble the windows/linux sources for the three capabilities
  * base: should run on any 64bit x86 cpu
  * popcnt: generate popcnt instruction
  * bmi2: use instructions introduced in haswell

If you observe a crash/misbehaviour in asmFish, please raise an issue here and give me the following information:
  * name of the executable that crashed/misbehaved
  * exception code and exception offset in the case of a crash
  * a log of the commands that were sent to asmFish by your gui before the crash

Simply stating that asmFish crashed in your gui is useless information by itself.
asmFish is known to have problems in the fritz15 gui, while it plays much better in the
fritz11 gui. Any help with this issue would be appreciated.

![asmFish](https://4.bp.blogspot.com/-oI7X4QF7G_M/V7l2QS2zMKI/AAAAAAAAPAI/eJoSxYATweAyUvRr47zpP6PC-F0OY7ItQCLcB/s320/asmfish.jpg)
