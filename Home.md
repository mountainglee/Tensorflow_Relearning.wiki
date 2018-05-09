1、Tensorflow 结构包括图和session。session里run，只计算和需要计算数相关的值。
2、尽量不要多图同时操作，因为每个Session会企图占用所有资源，并且多图间传数据需要回到Numpy层。
3、g=tf.Graph() 来创建新图，向这个图添加节点需要先把这个图设置成default（with g.as_default()）。
4、得到默认图：h=tf.get_default_graph()
