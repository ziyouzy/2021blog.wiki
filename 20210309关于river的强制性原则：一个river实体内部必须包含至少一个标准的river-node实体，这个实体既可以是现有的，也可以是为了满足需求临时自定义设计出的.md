关于river的强制性原则：  
**一个river实体内部必须包含至少一个标准的river-node实体，这个实体既可以是现有的，也可以是为了满足需求临时自定义设计出的**  

同时river内部并不规定必须只能是由river-node类型组成，也可以包含诸如for {temp := Net.conn.Read()}这样的结构  
river-node结构与非river-node结构共同组成了river结构  

另外，设计river层时为了满足一些简单的需求，允许设计独立的river-node实体(结构)与某个river实体(结构)进行数据对接  
也允许非river-node实体(结构)与某个river实体(结构)进行数据对接(如netConns)  

**但是不允许非river-node实体(结构)与river-node实体(结构)进行数据对接，遇到这种情况需要先把这两个实体封装成一个river实体**