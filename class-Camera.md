Camera class is relative camera which is derived from GameObject class. Relative camera signify that its const position is always zero in shader therefore that word space use 64 bit coordinate. Multiplication **objectTransform** * **Offset()** * **View()** * **Project()** transfer scene to view of camera. **ObjectTransform** * **Offset()** is need to transfer to 32 bit coordinate as input to drawing object.

# Know Issues:
It will need solve:

<img src="https://bhpfha-dm2305.files.1drv.com/y4myFpI4mOzvwb16oZGI4h7ApYNXp8rBKhiM6TGMK0emYGX4NBHrnkD4MR-87V5NTYoYSk5Th9guUVHT-DI5nkHjAMFVJy6ZhzIEumpc_aLbQ56IafmV_RFI5Jw_bTM7-Ez4fAPhZ7LgyuiE7fOx3bx31nN2JgDYXAd8L0hNaFunDTBT3CzueBdP7u3MuYycIWBLdu54gyR0rQ7e3JWWohvew?width=660&height=371&cropmode=none" width="660" height="371" />
