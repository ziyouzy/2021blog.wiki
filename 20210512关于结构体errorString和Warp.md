注意，errors.errorString是一个私有结构体字段，但是却可以对其采用Warp,Is,As这些方法  
因为这些方法写完整的话是errors.Warp()、errors.Is、errors.As  
他们本来就是和这些私有字段存在于同一个包内的  