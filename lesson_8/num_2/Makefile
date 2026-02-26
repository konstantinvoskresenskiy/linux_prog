CC = g++
CFLAGS = $(shell pkg-config --cflags zlib)
LIBS = $(shell pkg-config --libs zlib)

program: main.o
	$(CC) -o $@ $^ $(LIBS)

main.o: main.cc main.h
	$(CC) $(CFLAGS) -c $<

clean:
	rm -f program main.o
