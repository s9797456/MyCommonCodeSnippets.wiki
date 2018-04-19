package com.xinle.car.admin.common.util;

import java.io.StringReader;
import java.io.StringWriter;

import javax.xml.bind.JAXBContext;
import javax.xml.bind.JAXBException;
import javax.xml.bind.Marshaller;
import javax.xml.bind.Unmarshaller;

/**
 * Jaxb2.0 处理Xml与Object转换
 * 
 * @author lenovo
 *
 */
public class JaxbObjectAndXmlUtil {
	
	/**
	 * xml转实体对象
	 * @param xmlStr 字符串
	 * @param c 对象Class类型
	 * @return 对象实例
	 */
	@SuppressWarnings("unchecked")
	public static <T> T xml2Object(String xmlStr, Class<T> c) {
		try {
			JAXBContext context = JAXBContext.newInstance(c);
			Unmarshaller unmarshaller = context.createUnmarshaller();

			T t = (T) unmarshaller.unmarshal(new StringReader(xmlStr));

			return t;

		} catch (JAXBException e) {
			e.printStackTrace();
			return null;
		}

	}

	/**
	 * 实体对象转xml
	 * @param object 对象
	 * @return 返回xmlStr
	 */
	public static String object2Xml(Object object) {
		try {
			StringWriter writer = new StringWriter();
			JAXBContext context = JAXBContext.newInstance(object.getClass());
			Marshaller marshal = context.createMarshaller();

			marshal.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, true); // 是否在转换成xml时同时进行格式化（即按标签自动换行，否则即是一行的xml） 
			marshal.setProperty(Marshaller.JAXB_ENCODING, "UTF-8");      // xml的编码方式,默认为utf-8
			marshal.setProperty(Marshaller.JAXB_FRAGMENT, false);        // 是否省略xml头信息
			marshal.setProperty("jaxb.encoding", "utf-8");               // 设置编码格式 utf-8
			marshal.marshal(object, writer);

			return new String(writer.getBuffer());

		} catch (Exception e) {
			e.printStackTrace();
			return null;
		}

	}

	/**
	 * 测试
	 * @param args
	 */
	public static void main(String[] args) {
//		/** 构造测试报文头对象 */
//		DataBean dataBean = new DataBean();
//		dataBean.setBatch_no("N20150204");
//		dataBean.setData_type("000001");
//		dataBean.setVersion("v1.0");
//		dataBean.setUser_name("xx");
//		dataBean.setMsg_sign("未知");
//		dataBean.setRd_num("6631383");
//		dataBean.setRd_time("20150204");
//		dataBean.setK_sign("75CC479AAC09F00BA28F0E968B1BC9D1B90ADCC2");
//
//		/** 构造测试报文体对象 */
//		RegBean regBean = new RegBean();
//		regBean.setReg_sn("REG20150204");
//		regBean.setUser_id(12);
//		regBean.setReg_no("33");
//		regBean.setReg_way("pc");
//		regBean.setSet_time("20150204 16:18");
//		regBean.setRet_url("未知");
//		regBean.setRemarks("无备注");
//
//		MsgRegBean msgBean = new MsgRegBean();
//		List<RegBean> regBeans = new ArrayList<RegBean>();
//		regBeans.add(regBean);
//		regBeans.add(regBean);
//
//		msgBean.setRegBeans(regBeans);
//		msgBean.setDataBean(dataBean);
//
//		String xmlStr = JaxbObjectAndXmlUtil.object2Xml(msgBean);// 构造报文 XML 格式的字符串
//		System.out.println("对象转xml报文： \n" + xmlStr);
//
//		MsgRegBean msgBean2 = JaxbObjectAndXmlUtil.xml2Object(xmlStr, MsgRegBean.class);
//		System.out.println("xml报文转对象： \n" + JSON.toJSONString(msgBean2));
	}
}
