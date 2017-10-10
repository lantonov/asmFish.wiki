![asmFish](https://4.bp.blogspot.com/-oI7X4QF7G_M/V7l2QS2zMKI/AAAAAAAAPAI/eJoSxYATweAyUvRr47zpP6PC-F0OY7ItQCLcB/s320/asmfish.jpg)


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


![asmFish logo](https://lh3.googleusercontent.com/QMYyo57vca-xwENkN79Aa1nGMtcpP1eMaokKOOygbJ8TbkdaWuKn1WR_wrk2S47FxtgJSgSf_L5OLunEc00bxhVi7xncBdZ_LNPca7QUqoV8n-t5s1rbWazCJnUU_YSFyYaeHK5Q4izAabhxbBJCiYYcoPDrSSQs2XgbX5fj2r0yJKnrtSFWeYDeDOMzOKIa8BNhqa43-BOgmEe-72_GA3nckAhlOB-PUzQhmYA2KZIj6ylLzoNEFqZRAO1sV6L6l2U4wX_iTbdcMf8Lf2TzDR0_oEvx1s4b_WrLJx2ZYNLYf_ew_uB1rgXBCoqTSakWDQm_Q8P6FgI8sUID0LzSMKT967t7mp3F7sUTXVuFAOzMh-zOVJ7HMaKcwVlgyPrucbdcYwcFB52p23Fyar0bEjmtyEOmjnuplgJwQAxpQbXUycsKRWpg_C5Nlarw_pITzjrImfxh5mCTvYevbechH1NVkSG2Ub2AkeIHYee9aQXGhJ_GmvijMe4Nww06YfvO6akYtZWyuMJ33ogCzR2Z5ELypfk1nmT6kQjOPWYAKp1vwbuAs2KAmC3YR5tTFYxbCakD7YqvBlc6syhlK8mrw6xJIEKnIi7kCPhWNfbFFQ=w1223-h490-no)
