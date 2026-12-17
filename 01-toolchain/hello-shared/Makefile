CROSS_COMPILE ?= aarch64-linux-gnu-
CC = $(CROSS_COMPILE)gcc
CFLAGS = -Wall -Wextra

TARGET = hello
LIB = libmessage.so

.PHONY: all clean

# Build the target executable and shared library
all: $(TARGET)

# Compile the library source into an object suitable for a shared library
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c

# Link the shared library
$(LIB): message.o
	$(CC) -shared message.o -o $(LIB)

# Compile the main program
main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c

# Link the main program with the shared library
# $$ORIGIN reaches the linker as $ORIGIN: the directory containing the executable
$(TARGET): main.o $(LIB)
	$(CC) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o $(TARGET)

# Clean up build files
clean:
	rm -f $(TARGET) $(LIB) *.o