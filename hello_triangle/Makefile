CC := g++
CC_C := gcc

CXXFLAGS := -std=c++11 -Iinclude
CFLAGS := -Iinclude

# Try to get GLFW flags from pkg-config if available
GLFW_CFLAGS := $(shell pkg-config --cflags glfw3 2>/dev/null)
GLFW_LIBS := $(shell pkg-config --libs glfw3 2>/dev/null)

ifeq ($(GLFW_CFLAGS),)
GLFW_CFLAGS :=
endif
ifeq ($(GLFW_LIBS),)
# Fallback libraries for Linux
GLFW_LIBS := -lglfw -ldl -lGL -pthread
endif

SRCS := hello_triangle.cpp src/glad.c
OBJS := $(SRCS:.cpp=.o)
OBJS := $(OBJS:.c=.o)

TARGET := hello_triangle

.PHONY: all clean run

all: $(TARGET)

$(TARGET): hello_triangle.o src/glad.o
	$(CC) $(CXXFLAGS) -o $@ $^ $(GLFW_LIBS)

hello_triangle.o: hello_triangle.cpp
	$(CC) $(CXXFLAGS) $(GLFW_CFLAGS) -c $< -o $@

src/glad.o: src/glad.c
	$(CC_C) $(CFLAGS) $(GLFW_CFLAGS) -c $< -o $@

clean:
	rm -f $(TARGET) hello_triangle.o src/glad.o

run: all
	./$(TARGET)
