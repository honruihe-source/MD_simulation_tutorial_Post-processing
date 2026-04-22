initial：
分子动力学初始化建模，包含分子的初始稳定化（min），然后进行分子动力学模拟（nve）,原子随机放置，前期需要稳定化，然后开始分子动力学模拟，
观察分子的轨道变化min和nve

Improved.min.lmp:
在大量的分子区域里，划出一片圆柱区域，内部塞上原子1，外部都是原子2，然后进行最小化，导出最小化后的数据improved.min.data

improved.md.lmp:
使用数据improved.min.data进行分子动力学模拟，圆柱内的原子逐渐扩散到外部，输出图片


Going further with exercises
...


