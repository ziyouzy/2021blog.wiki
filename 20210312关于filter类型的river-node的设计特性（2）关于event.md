请看如下代码：  

    if bytes.Equal(p.checkCRC16(raw[p.FilterStartIndex:], !p.config.IsBigEndian),crc){
		if p.countor != 0{
			p.countor = 0
			p.config.Events <-NewEvent(CRC_RECOVERED,p.config.UniqueId,
					fmt.Sprintf("已从第%d次CRC校验失败中恢复，当前系统设定的最大失败次数为%d,"+
					   "但是当前这一字节数组存在大小端颠倒的问题",p.countor,p.config.NotPassLimit))
		}

		p.config.Events <- p.event_upsidedown

		p.bytesHandler.Reset()
		p.bytesHandler.Write(raw)//通过crc校验后，再阉割掉后两位校验位
		p.config.News_Pass <-p.bytesHandler.Bytes()

		return true

	}
    }

似乎尽管“错误的数据”和error不能并存，但是“正确的数据”和event是可以并存的