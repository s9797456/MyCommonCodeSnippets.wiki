package com.xinle.car.admin.common.util;

import java.io.UnsupportedEncodingException;
import java.text.DecimalFormat;
import java.util.Random;
import java.util.UUID;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class StringUtil extends org.apache.commons.lang3.StringUtils {
//	private static final int HASH_INTERATIONS = 1024;
//	private static final int SALT_SIZE = 8;
	private static Random random = new Random();
	private static final String REGEX_MOBILE = "^((13[0-9])|(14[5|7])|(15([0-3]|[5-9]))|(18[0,5-9]))\\d{8}$"; 
	private static DecimalFormat df = new DecimalFormat("######0.00");
	
	public static String formatWith2Decimal(Double value) {
		if(null == value) {
			return "0.00";
		}
		return df.format(value);
	}
	/**
	 * 生成随机数
	 */
	public static String generateUUID() {
		return UUID.randomUUID().toString().replaceAll("-", "");
	}

	/**
	 * 生成用户登陆后的Token
	 * @return
	 */
	public static String generateToken() {
		return generateLetter(10);
	}
	
	/**
	 * 生成指定长度字母随机字符串（随机大小写）
	 * 
	 * @param length
	 * @return
	 */
	public static String generateLetter(int length) {
		String base = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
		StringBuffer sb = new StringBuffer();
		for (int i = 0; i < length; i++) {
			int number = random.nextInt(base.length());
			sb.append(base.charAt(number));
		}
		return sb.toString();
	}

	/**
	 * 根据指定长度生成纯数字的随机数
	 * 
	 * @param length
	 */
	public static String generateNumber(int length) {
		StringBuilder sb = new StringBuilder();
		for (int i = 0; i < length; i++) {
			sb.append(random.nextInt(10));
		}
		return sb.toString();
	}
	
	/**  
	 * 判断字符串是否为小数或者整数  
	 *   
	 * @param str  
	 * @return  
	 */  
	public static boolean isDouble(String str) {  
		Pattern pattern1 = Pattern.compile("^\\d+$|-\\d+$"); // 就是判断是否为整数
		Pattern pattern2 = Pattern.compile("\\d+\\.\\d+$|-\\d+\\.\\d+$");//判断是否为小数
	    Matcher isNum1 = pattern1.matcher(str);  
	    Matcher isNum2 = pattern2.matcher(str);  
	    if (isNum1.matches() || isNum2.matches()) {  
	        return true;  
	    }  
	    return false;  
	}
	
	/**
	 * 转换字符串为Interger
	 * @param str
	 * @return
	 */
	public static Integer convertToInt(String str) {
		try {
			return Integer.parseInt(trim(str));
		} catch (Exception e) {
			return null;
		}
	}
	
	/**
	 * 按照给定的进制格式化字符串成
	 */
	public static Integer formatAsInteger(String body, int radix) {
		try {
			return Integer.valueOf(body, radix);
		} catch (Exception e) {
//			logger.error("格式化失败:", e);
		}
		return null;
	}
	
	public static boolean checkMobile(String mobile) {
		return Pattern.compile(REGEX_MOBILE).matcher(mobile).matches();
	}
	
	public static int getStringLength(String str,String encoding) throws UnsupportedEncodingException{
	    if(isBlank(str)) {
	        return 0;
	    } else {
	    	return str.getBytes(encoding).length;
	    }
	}
	
//	/**
//	 * 生成安全的密码，生成随机的16位salt并经过1024次 sha-1 hash
//	 */
//	public static String entryptPassword(String plainPassword) {
//		String plain = Encodes.unescapeHtml(plainPassword);
//		byte[] salt = Digests.generateSalt(SALT_SIZE);
//		byte[] hashPassword = Digests.sha1(plain.getBytes(), salt, HASH_INTERATIONS);
//		return Encodes.encodeHex(salt)+Encodes.encodeHex(hashPassword);
//	}
//	
//	/**
//	 * 验证密码
//	 * @param plainPassword 明文密码
//	 * @param password 密文密码
//	 * @return 验证成功返回true
//	 */
//	public static boolean validatePassword(String plainPassword, String password) {
//		String plain = Encodes.unescapeHtml(plainPassword);
//		byte[] salt = Encodes.decodeHex(password.substring(0,16));
//		byte[] hashPassword = Digests.sha1(plain.getBytes(), salt, HASH_INTERATIONS);
//		return password.equals(Encodes.encodeHex(salt)+Encodes.encodeHex(hashPassword));
//	}
}
