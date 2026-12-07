# Compiler and flags
CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall -g

# Default target (runs when you type 'make')
all: hello libmessage.so

# Link object files into the final executable
hello: main.o libmessage.so
	$(CC) $(CFLAGS) -o hello main.o -L ./ -l message -Wl,-rpath='$$ORIGIN'

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c

libmessage.so: message.o
	$(CC) $(CFLAGS) -shared -o libmessage.so message.o

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c

# Clean up generated files (runs when you type 'make clean')
.PHONY: all clean
clean:
	rm -f *.o *.so hello