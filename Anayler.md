# Sorting Algorithm

## Counting Sort (abbr. count)

```c
void countingsort(int *a, int count);
```

计数排序

- 找到最大数据: 消耗 count 次比较运算 (`int getMax(int *a, int count)`)，设最大数为k
- 建立辅助数组，大小是`max+1`， 将数据作为对应辅助数组下标，消耗count次运算
- 扫描数组，将数据还原，消耗 k 次运算
- 综上： 内存消耗：(max + 1) * sizeof(int), 运算 count * 2 + k 次， 算法复杂度：O(n+k)

## Quick Sort

```c
//non recursive
void quicksort(
	void *base, 
	int num,   
	int width, 
	int(*cmp)(const void *, const void *) 
    // function for compare if(a>b) return > 0, vice versa
);
```

```c
//recursive version
void quicksort_simple(int *a, int count);
```

non recursive version:


- 类似库函数的实现(基于 Microsoft 的 C Library) 
- 限制： 支持 2^32^ (4G)个数据, 对于`int`相当于16GB数据, 对于`double`相当于32GB数据
- 使用保存32个指针的堆栈分别保存等待递归的指针
- Optimize 

  - 每次将较长的数组压入堆栈, 从而保证能处理更多的数据
  - GNU `glibc` 中将 `#define MAX_THRESH 4`, 4 一下的数组交给insertion sort, 而Microsoft `#define CUTOFF 8     ` 8一下的交给insertion sort
  	 GNU `glibc` 将堆栈设置大小为`#define STACK_SIZE	(CHAR_BIT * sizeof(size_t))`也就是256个指针堆栈(64位:1024个)




- 复杂度：

  - 在最好的情况下：每次恰好将数组分成两半，每次递归需要, 对于n个数据, 需要n次比较, 假设时间是 T(n) , 那么T(n) = 2*T(n/2) + n，从而T(n) = O(nlogn),

  - 最坏情况：数组是正序或者是逆序, 每次递归需要比较`n-1`次, 所以总共`(n-1)+(n-2)+...+1=n(n-1)/2`, 从而复杂度是O(n^2^)

  - 对于平均时间, 假设分割`P(n) = cn`, 那么
    $$
    T(n) = P(n) + \frac{1}{n} \sum_{k=1}^{n}(T(k-1)+T(n-k))
    $$
    所以, 
    $$
    T(n) = P(n) + \frac{2}{n} \sum_{k=0}^{n-1}T(k) = P(n) + \frac{2}{n}S(n-1)
    $$
    解得, 
    $$
    T(n)=cn(2log(n)+2\epsilon-3)+c(2log(n)+2\epsilon+1)+\frac{5c}{6n}+O(\frac{1}{n^2})
    $$
    从而 T(n) = O(nlogn)

    

# class Analyzer

Analyzer 是一个很方便使用的代码性能分析工具

使用 OpenGL 绘制时间与数据量的函数图像

这是一个跨平台的分析工具，在非Windows系统下编译会关闭内存检测和最优函数的高亮显示等依赖Windows API的功能

## Usage

- `Analyzer an;` 

- 首先注册函数(原型如下), 通过C++重载来实现对不同函数类型的支持

  原型 `void registerFunction(void(*fun)(T *, int), const char*, glm::vec3 clr=glm::vec3(-1.0f, 0.0f, 0.0f));` 

  比如 `an.registerFunction(selectsort, "Select");`

- 接下来注册数据生成函数

  原型 `void registerData(T *(*fun)(int count));`

  示例 `an.registerData(genArr);`

- 然后注册数据经过函数处理后的数据回调函数

  原型 `void registerDataDealer(void(*_d)(int *a, int n, bool sorted, const char *nam, double time));`

  比如 `an.registerDataDealer(writeData);`

- 然后设置数据的起始值和步长

  原型 `void setDataAmount(int _start, int _end, int _step);`

  示例 `an.setDataAmount(0, 10000, 100);`

- 最后一步，让分析器开始工作

  `an.benchmark();`

所以最终整个使用非常简单

```c
an.registerFunction(selectsort, "Select");
//an.registerDataDealer(writeData);   //可以不设置
an.registerData(genArr);
//an.setDataAmount(0, 10000, 100); //如果不设置就是默认值
an.benchmark();
```

## Data Structure

#### Major Data

1. 保存函数指针的容器

   `std::vector<void(*)(T *a,T *b)>fun2;`

   `std::vector<void(*)(T *a, int count)>fun1;` 

2. 保存函数名称的容器

   `std::vector<const char *>funs;`

3. 保存时间的容器

   `std::vector<double>time;`

4. 保存函数对应颜色的容器

   `std::vector<glm::vec3>color;`

5. 数据相关

   `T *(*genData)(int count);`

   `T *data;`

#### Settings

1. 数据量的起始、终止和步长

   `int step;`
   `int start, end;`

2. 允许绘图 `int enablePlot;`

3. 抗锯齿 `int anti_aliasing;`

#### Plotter

1. 顶点的数据结构

   ```c++
   struct Vertex
   {
   	glm::vec3 position;
   	glm::vec3 color;
   };
   ```

2. 函数图像的顶点缓冲数组、索引缓冲数组、以及顶点、索引、顶点属性对象

   类似的还有内存图像和文字的VAO,VBO以及相应顶点缓冲数组

   ```c++
   std::vector<Vertex>graph; //Vertex Buffer
   std::vector<GLuint>indices;
   GLuint VAO;   //Vertex Array Object
   GLuint EBO;   //Element Buffer Object
   GLuint VBO;   //Vertex Buffer Object
   ```

3. 一些画图需要的参数

   ```c++
   GLfloat originx, originy;
   GLfloat arrowSize;
   ```

   >  对应原点坐标和箭头的大小

   ```c++
   static Camera *camera;
   Shader *shader;
   ```

   > 相应的摄像机类和着色器类

   ```c++
   const unsigned int SCR_WIDTH = 800;
   const unsigned int SCR_HEIGHT = 600;
   ```

   > 屏幕的宽和高

4. 外部类

   ```c++
   //https://learnopengl.com/code_viewer_gh.php?code=src/1.getting_started/7.4.camera_class/camera_class.cpp
   static Camera *camera; //摄像机类
   //https://learnopengl.com/code_viewer_gh.php?code=src/1.getting_started/3.3.shaders_class/shaders_class.cpp
   Shader *shader;        //着色器类
   ```

   摄像机类相比原有的代码进行了改动，将移动设置为2D, 同时增加了自动移动摄像机的函数

## Functions Introduction

```c++
template<class T>
void Analyzer<T>::benchmark()
```

这相当于整个类的`main`函数

- 函数运行第一步检测各个必要函数是否注册, 检查设置
- 如果允许画图, 那么就调用`plot_new();` 创建画图窗口、初始化数据、创建 VAO, VBO, EBO etc.
- 使用注册的数据生成函数获取数据, 调用数据处理回调函数
- 进入循环不断调用函数
  - 获取当前内存占用 M1，同时注册一个定时器不断检查内存占用，取最高值M2
  - 开始计时，调用函数，停止计时
  - 取消定时器，记录内存占用M2-M1， 记录时间消耗
  - 将生成的数据交给数据处理回调函数
  - 遍历一遍函数后，进行绘图和输出

```c++
template<class T>
void Analyzer<T>::plot_update()
```

主要的画图函数

- 将时间值和相应的步长、起始点计算出所有点的(x,y,z)位置

- 在调用`plot_new()`后的第一次调用将第一次的时间值作为所有点的值

```c++
template<class T>
void Analyzer<T>::plot_new();
```

画图的准备函数

- 创建窗口和输入窗口相关参数，包括`anti_aliasing`等设置
- 通过`Shader`类读入GLSL代码，设置`camera`类
- 为线、文字生成对应的VAO,VBO,EBO
- 初始化画图相关的参数

```c++
template<class T>
void Analyzer<T>::initText(int src_w, int scr_h);
template<class T>
void  Analyzer<T>::renderText(const char *text, glm::vec3 pos, GLfloat scale, glm::vec3 color);
template<class T>
void  Analyzer<T>::plot_name()；
```

负责初始化文本对应的参数，加载ASCII码集，获取它们对应的字符字形 

`renderText`可以渲染一个单独的字符串

`plot_name()`通过`for`循环实现渲染全部字符串

# class 一览

```c++
template<class T>
class Analyzer
{
public:
	Analyzer();
    //register data call back
	void registerData(T *(*fun)(int count));
	//register function to test
	void registerFunction(void(*fun)(T *a, int count), const char*s, glm::vec3 clr=glm::vec3(-1.0f, 0.0f, 0.0f));
	void registerFunction(void(*fun)(T *a, T *b));
    //cancel registered function
    //return 0:succeed   1:can't find
	int cancelFunction(const char*s);
    //register Data Callback
	void registerDataDealer(void(*_datadealer)(int *arr, int n, bool sorted, const char *name, double time));
    //test all registered function
	void benchmark();
    //determine starting amount, ending amount & step
	void setDataAmount(int _start, int _end, int _step);
    //print Memory info
	void printMem();
    
	//new plot prepare
	void plot_new();
    //plotter clean up
	void plot_cleanup();
    //update graph acoording to time
	void plot_update();
    //refresh the graph
	void plot_refresh();
    //refresh or update graph according to settings
	void plot_request();
    //plot memory
    void plot_mem();
    //plot the name of the function
	void plot_name();

    //functions & their info container
	std::vector<void(*)(T *a, int count)>fun1;
	std::vector<void(*)(T *a,T *b)>fun2;
    //function name
	std::vector<const char *>funs;
    //map
	std::vector<int>which;
    //cost of time
	std::vector<double>time;
    //function cost
	std::vector<FunctionCost>funcost;
    //function's color on graph
	std::vector<glm::vec3>color;
    //data generation & callback function pointer
	T *(*genData)(int count);
	T *data;
	void (*datadealer)(int *arr, int n, bool sorted, const char *name, double time);
	int step;
	int start, end;
	
    //settings
	int enablePlot;
	int anti_aliasing;
    //Vertex Array
	std::vector<Vertex>graph;
	//indices array
	std::vector<GLuint>indices;
	GLuint VAO, EBO, VBO;
	GLFWwindow* window;
    //the origin, z if set as 0.0f
	GLfloat originx, originy;
	GLfloat arrowSize;
    //current index of vertex array
	GLuint cidx;
	Shader *shader;
	int firstTimeCall;
    //if graph window is foucesd
	static int focused;
	//callbacks for glfw library
	static void framebuffer_size_callback(GLFWwindow* window, int width, int height);
	static void window_focus_callback(GLFWwindow* window, int _focused);
	static void scroll_callback(GLFWwindow* mwindow, double xoffset, double yoffset);
	//calculate position
	void larr(std::vector<Vertex>&res, std::vector<double>&src, int count, GLfloat stretch, GLfloat base);
	static Camera *camera;
    //lines pos
	std::vector<Vertex>lines;
	GLuint VAO_lines, VBO_lines;
    //memory Graph
    std::vector<Vertex> MemGraph;
	std::vector<GLuint>Memindices;
	GLuint VAOM, VBOM, EBOM;

	//timers & callback to get memory info
	static std::vector<FunctionInfo>funinfo;
	static VOID CALLBACK getMemInfo(PVOID lpParam, BOOLEAN TimerOrWaitFired);
	static HANDLE thisProcess;
	double TimeCutOff;
    
    //text
	Shader *textShader;
	// FreeType
	FT_Library ft;
	FT_Face face;
	GLuint textVAO, textVBO;
	std::map<GLchar, Character> Characters;
	void initText(int src_w, int scr_h);
	void renderText(const char *text, glm::vec3 pos, GLfloat scale, glm::vec3 color);
private:
    //generate aixs' vertices
	int makeaxis();
	void addvertex(glm::vec3 pos, glm::vec3 clr);
	void addLineIdx(GLuint start, GLuint end);
	const unsigned int SCR_WIDTH = 800;
	const unsigned int SCR_HEIGHT = 600;
	double maxTime;
	int axiscnt;
	float deltaTime = 0.0f;	// time between current frame and last frame
	float lastFrame = 0.0f;
    //if the window should end
	int shouldEnd;
    //if it is currently showing memory
	int ifMemView;
};
```

## 定义的结构

```c++
//characters
struct Character {
	GLuint TextureID;   // ID handle of the glyph texture
	glm::ivec2 Size;    // Size of glyph
	glm::ivec2 Bearing;  // Offset from baseline to left/top of glyph
	GLuint Advance;    // Horizontal offset to advance to next glyph
};
//function information
struct FunctionInfo
{
	DWORD iniMem;
	DWORD maxMem;
	double maxTime;
};
//the cost of function
struct  FunctionCost
{
	//memory Usage
	DWORD mem;
};
//Timer callback parameter
struct TimerCallBackPara {
	int k;
	HANDLE process;
};
```

# 依赖的库

1. GLFW 3.2.1 `<GLFW\glfw3.h>`  http://www.glfw.org/
2. GLAD  `<glad\glad.h>` https://github.com/Dav1dde/glad
3. FreeType `<ft2build.h>` https://www.freetype.org/
4. 最后感谢 https://learnopengl.com/ 教会了我如何使用OpenGL

   