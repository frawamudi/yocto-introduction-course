# Allow overriding the toolchain prefix (e.g., CROSS_COMPILE=aarch64-linux-gnu-)
CROSS_COMPILE ?=
CC = $(CROSS_COMPILE)gcc
CFLAGS = -Wall -Wextra -O2

# Default target: build both the shared library and the application
all: libmessage.so hello

# Compile the library source into a position-independent object file (-fPIC)
# Recompiles automatically if message.c or message.h changes
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

# Link the library object file into a shared library (-shared)
libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o

# Compile the application source into an object file
# Recompiles automatically if main.c or message.h changes
main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

# Link the application object against libmessage.so using its library name (-lmessage)
hello: main.o libmessage.so
	$(CC) -o hello main.o -L. -lmessage

# Remove the executable, shared library, and object files
clean:
	rm -f message.o main.o
