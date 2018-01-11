@Test
	public void Test003() throws Exception {
		Map<String, String> map = getLatitude("地址","区域-例如:天津");
		System.out.println(map.get("lng")+","+map.get("lat"));
	}

	public static Map<String, String> getLatitude(String address,String city) {
		try {
			// 将地址转换成utf-8的16进制
			address = URLEncoder.encode(address, "UTF-8");
			// 如果有代理，要设置代理，没代理可注释
			URL resjson = new URL("http://api.map.baidu.com/geocoder/v2/?address="+address+"&city="+city+"&output=json&ak=ZUONbpqGBsYGXNIYHicvbAbM&callback=showLocation");
			
			BufferedReader in = new BufferedReader(new InputStreamReader( resjson.openStream()));
			String res;
			StringBuilder sb = new StringBuilder("");
			while ((res = in.readLine()) != null) {
				sb.append(res.trim());
			}
			in.close();
			String str = sb.toString();
			//System.out.println("return json:" + str);
			if(str!=null&&!str.equals("")){
				Map<String, String> map = null;
				int lngStart = str.indexOf("lng\":");
				int lngEnd = str.indexOf(",\"lat");
				int latEnd = str.indexOf("},\"precise");
				if (lngStart > 0 && lngEnd > 0 && latEnd > 0) {
					String lng = str.substring(lngStart + 5, lngEnd);
					String lat = str.substring(lngEnd + 7, latEnd);
					map = new HashMap<String, String>();
					map.put("lng", lng);
					map.put("lat", lat);
					return map;
				}
			}
		} catch (Exception e) {
			e.printStackTrace();
		}
		return null;
	}