CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc

all: hello libmessage.so

message.o: message.c message.h
	$(CC) -fPIC -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared message.o -o libmessage.so

main.o: main.c message.h
	$(CC) -c main.c -o main.o

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage -o hello

clean:
	rm -f hello libmessage.so *.o

.PHONY: all clean
