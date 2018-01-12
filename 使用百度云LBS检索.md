<!DOCTYPE html>
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
	<meta http-equiv="Access-Control-Allow-Origin" content="*">
	<link rel="stylesheet" href="bootstrap/css/bootstrap.css"> 
	<link rel="stylesheet" href="http://api.map.baidu.com/library/DrawingManager/1.4/src/DrawingManager_min.css" />
	<link rel="stylesheet" href="http://api.map.baidu.com/library/SearchInfoWindow/1.5/src/SearchInfoWindow_min.css" />
	<title>圆形区域搜索用户数据</title>
	<style type="text/css">
		/*标题*/
		#pageHeader{
		    background:rgb(249, 249, 249);
		    border-bottom:1px solid #EDEDED;
		}
		section a{
			text-decoration:none;  /*超链接无下划线*/
			color: #000000;
		}
		section a:hover{
			color: #177BBB;
			font-weight: bolder;
			font-size: 110%;
			text-decoration:none;  /*超链接无下划线*/
		}
		#companyList a:visited {
			color: #aaa;
			font-weight: bolder;
			font-size: 110%;
			text-decoration:none;  /*超链接无下划线*/
		}
		.map .row {
		    padding: 0px;
		    margin: 0px;
		}
		.row {
		    margin-right: -15px;
		    margin-left: -15px;
		}
		/*搜索框*/
		.rightCover {
		    position: fixed;
		    width: 100%;
		    height: 100%;
		    top: 0px;
		    background: #000;
		    z-index: 10;
		    opacity: 0.7;
		    display: none;
		    text-align: center;
		}
		/*搜索框下的img*/
		.rightCover img {
		    width: 100px;
		    height: 100px;
		    position: absolute;
		    margin-left: -50px;
		    left: 50%;
		    top: 50%;
		    margin-top: -50px;
		    vertical-align: middle;
		}
		/*响应*/
		@media (max-width: 1200px) {
	        #allmap{
	            width: 100%;height:400px;overflow: hidden;
	        }
	        .companyList{
	            width: 100%;
	        }
	        .ditu-dao{
	            top:70px;
	            
	        }
	        .sth{
	            display: none;
	        }
	    }
	    @media (min-width: 1201px) {
	        #allmap{
	            width: 100%;height: calc(100% - 61px);position: absolute;
	        }
	        .companyList{
	            position: absolute;right: -900px;z-index: 1;width: 900px;top:60px;
	        }
	        .ditu-dao{
	            top:70px;
	            margin-right: 0px;
	        }
	
	    }
	    /*搜索框下面的地区(文字框)*/
	    .ditu-dao {
		    position: absolute;
		    z-index: 1;
		    right: 25px;
		}
		.ditu-daoright {
		    width: 360px;
		    float: left;
		    background: #fff;
		    padding: 10px 0;
		    box-shadow: 1px 1px 5px #999;
		    position: relative;
		    border-radius: 3px;
		}
		.di-frn {
		    border-right: 1px solid #F9F9F9;
		    float: left;
		    min-width: 90px;
		    max-width: 120px;
		    padding-left: 20px;
		    line-height: 30px;
		    position: relative;
		    cursor: pointer;
		}
		.di-frn .xia {
			background-position:0px -8px; 
		}
		.di-frn em {
		    float: left;
		    max-width: 80px;
		    padding-right: 15px;
		    overflow: hidden;
		    text-overflow: ellipsis;
		    white-space: nowrap;
		}
		em {
		    font-style: normal;
		}
		
		.di-frn span {
		    float: right;
		    width: 13px;
		    height: 8px;
		    background: url(img/top-bum.png) no-repeat;
		    position: relative;
		    top: 11px;
		    right: 9px;
		}
		.ditu-daoright input {
		    outline: none;
		    border: none;
		    border-left: 1px solid #E7E7E7;
		    padding-left: 13px;
		    height: 30px;
		    line-height: 30px;
		    width: 180px;
		}
		.ditu-daoright .rig-search {
		    float: right;
		    width: 30px;
		    height: 30px;
		    background:url(img/sear.jpeg) no-repeat;
		    margin-right: 10px;
		    cursor: pointer;
		}
		
		/*右侧条件查询*/
		.comSearchTab {
		    padding: 10px 0 10px;
		    line-height: 35px;
		}
		.comSearchTag {
		    color: #9a9a9a;
		    font-size: 14px;
		    margin: 0px 10px;
		}
		.m-r {
		    margin-right: 15px;
		}
		.comSearchItem.active {
		    padding: 5px;
		    background-color: #177bbb;
		    color: #fff;
		    font-weight: bold;
		    text-align: center;
		    white-space: nowrap;
		    vertical-align: baseline;
		    border-radius: .25em;
		}
		.comSearchItem {
		    margin-right: 20px;
		}
		
		/*文字区域的 伸缩按钮*/
		.sth {
		    position: absolute;
		    top: 50%;
		    margin-top: -20px;
		    right: 0px;
		}
		/**/
		.arrow-right{
		    padding: 51px 28px;
		    background: url(img/lrpop.png) no-repeat scroll 0 -226px;
		    float: right;
		    right: 0;
		    cursor: pointer;
		    position: absolute;
		    z-index: 1;
		}
		.arrow-left{
		    padding: 51px 28px;
		    background: url(img/lrpop.png) no-repeat scroll 0 0px;
		    float: right;
		    right: 0;
		    cursor: pointer;
		    position: absolute;
		    z-index: 1;
		}
		/*右侧 文字区域*/
		.companyList {
		    font-size: 14px;
		    color: #4F4F4F;
		    padding: 10px 10px 10px 10px;
		    background: #fff;
		    height: calc(100% - 61px);
		    overflow: auto;
		    display: none;
		}
		/*列表*/
		.comTable {
		    margin-bottom: 0px;
		    width: 100%;
		    font-size: 13px;
		}
		
		.acction-right {
			margin-right: 0px;
			animation: popleft 0.5s;
			-moz-animation: popleft 0.5s;
			-webkit-animation: popleft 0.5s;
		}
			
		.acction-left {
			display: block;
			margin-right: 48%;
			animation: popright 0.5s;
			-moz-animation: popright 0.5s;
			-webkit-animation: popright 0.5s;
		}
		
		.acction-out {
			opacity: 0;
			animation: fadeOut 5s;
			-moz-animation: fadeOut 5s;
			-webkit-animation: fadeOut 5s;
		}
		
		@keyframes popleft {
			0% {
				margin-right: 48%;
			}
			100% {
				margin-right: 0px;
			}
		}
		
		@-moz-keyframes popleft {
			0% {
				margin-right: 48%;
			}
			100% {
				margin-right: 0px;
			}
		}
		
		@-webkit-keyframes popleft {
			0% {
				margin-right: 48%;
			}
			100% {
				margin-right: 0px;
			}
		}
		
		@keyframes popright {
			0% {
				margin-right: 0px;
			}
			100% {
				margin-right: 48%;
			}
		}
		
		@-moz-keyframes popright {
			0% {
				margin-right: 0px;
			}
			100% {
				margin-right: 48%;
			}
		}
		
		@-webkit-keyframes popright {
			0% {
				margin-right: 0px;
			}
			100% {
				margin-right: 48%;
			}
		}
		
		@keyframes fadeOut {
			0% {
				opacity: 1;
			}
			80% {
				opacity: 1;
			}
			100% {
				opacity: 0;
			}
		}
		
		@-moz-keyframes fadeOut {
			0% {
				opacity: 1;
			}
			80% {
				opacity: 1;
			}
			100% {
				opacity: 0;
			}
		}
		
		@-webkit-keyframes fadeOut {
			0% {
				opacity: 1;
			}
			80% {
				opacity: 1;
			}
			100% {
				opacity: 0;
			}
		}
		
		.search-range-title{
			height: 38px;
			line-height: 38px;
			font-size: 1.5rem;
			color: #9a9a9a;
			float: left;
			width: 5%;
			min-width:60px;
			text-align: center;
		}
		.operating-state-content-more{
			float: right;
			height: 38px;
			line-height: 35px;
			color: #666;
			font-size: 14px;
			background: url(../Images/icon_slideDown.png) no-repeat;
			background-position: right center;
			padding-right: 15px;
			cursor: pointer;
		}
		.search-range-content{
			float: left;
			width:80%;
			height: 38px;
			overflow:hidden;
		}
		
	</style>
</head>
<body>
	<div id="pageHeader">
            <h2>天津武清区注销企业展示示例</h2>
    </div>
	<div class="content-container map">
			<div class="row">
				<!--
                	作者：offline
                	时间：2017-12-27
                	描述：地图容器
                -->
				<div id="allmap"></div>
				<!--
                	作者：offline
                	时间：2017-12-27
                	描述：搜索框
                -->
				<div id="ditu-dao" class="ditu-dao">
					<div class="ditu-daoright">
						<div id="di-frn" class="di-frn"> <em>武清区</em> <span class="xia"></span> </div>
						<input placeholder="请输入公司名称或地址" id="scity" type="text"> 
						<span id="rig-search" class="rig-search"></span> 
					</div>
				</div>
				<!--
                	作者：offline
                	时间：2017-12-27
                	描述：展开/收起  列表
                -->
				<div id="sth" class="sth sth-off acction-right"><i class="arrow-right"></i></div>
				<!--
                	作者：offline
                	时间：2017-12-27
                	描述：列表
                -->
				<div id="companyList" class="companyList" >
					<section class="panel b-a m-b-sm">
						<div id="comSearch" class="comSearch">
							<div class="comSearchTab">
								<span class="comSearchTag m-r">当前区域  </span>
								<span id="comArea" style="color: #5A91B7;font-size: 16px;">未选择</span>
								<span id="comRadius" style="margin-left: 10px;color: #aaa;">附近 0 KM以内</span>
								<span id="countEnt" style="color: #aaa;">共查询到 : 0 家企业</span>
							</div>
						</div>
						<!--
                        	作者：offline
                        	时间：2017-12-28
                        	描述：高级查询 按照成立年份
                        -->
                       
						<div class="comSearchTab"> 
							<span class="comSearchTag m-r">企业类型</span>
							<a onclick="filterType(this,'')" href="javascript:;" class="comSearchItem active">全部</a>
							<a onclick="filterType(this,'1')" href="javascript:;" class="comSearchItem">注册</a>
							<a onclick="filterType(this,'0')" href="javascript:;" class="comSearchItem">注销</a>
						</div>
						 <div style="clear:both"></div>
                        <div class="comSearchTab">
	                        <div class="search-range-title comSearchTag m-r">企业类型 </div>
				            <div class="search-range-content">
				            	<a onclick="filterEntType(this,'')" href="javascript:;" class="comSearchItem active">全部</a>
								<a onclick="filterEntType(this,'有限责任公司')" href="javascript:;" class="comSearchItem">有限责任公司</a>
								<a onclick="filterEntType(this,'集体所有制')" href="javascript:;" class="comSearchItem">集体所有制</a>
								<a onclick="filterEntType(this,'农民专业合作经济组织')" href="javascript:;" class="comSearchItem">农民专业合作经济组织</a>
								<a onclick="filterEntType(this,'股份有限公司')" href="javascript:;" class="comSearchItem">股份有限公司</a>
								<a onclick="filterEntType(this,'个人独资企业')" href="javascript:;" class="comSearchItem">个人独资企业</a>
								<a onclick="filterEntType(this,'个体工商户')" href="javascript:;" class="comSearchItem">个体工商户</a>
								<a onclick="filterEntType(this,'有限合伙企业')" href="javascript:;" class="comSearchItem">有限合伙企业</a>
								<a onclick="filterEntType(this,'外商投资企业')" href="javascript:;" class="comSearchItem">外商投资企业</a>
								<a onclick="filterEntType(this,'股份合作制')" href="javascript:;" class="comSearchItem">股份合作制</a>
								<a onclick="filterEntType(this,'全民所有制')" href="javascript:;" class="comSearchItem">全民所有制</a>
								<a onclick="filterEntType(this,'联营')" href="javascript:;" class="comSearchItem">联营</a>
								<a onclick="filterEntType(this,'普通合伙企业')" href="javascript:;" class="comSearchItem">普通合伙企业</a>
								<a onclick="filterEntType(this,'台、港、澳投资企业')" href="javascript:;" class="comSearchItem">台、港、澳投资企业</a>
								<a onclick="filterEntType(this,'内资分公司')" href="javascript:;" class="comSearchItem">内资分公司</a>
								<a onclick="filterEntType(this,'非公司私营企业')" href="javascript:;" class="comSearchItem">非公司私营企业</a>
								<a onclick="filterEntType(this,'股份制企业')" href="javascript:;" class="comSearchItem">股份制企业</a>
				            </div>
				            <div class="operating-state-content-more comSearchTag">更多</div>
				        </div>
				        <div style="clear:both"></div>
						<div class="comSearchTab"> 
							<span class="comSearchTag m-r">注册资本</span>
							<a onclick="filterRegist(this,'0-0')" href="javascript:;" class="comSearchItem active">全部</a>
							<a onclick="filterRegist(this,'0-99')" href="javascript:;" class="comSearchItem">0-100万</a>
							<a onclick="filterRegist(this,'100-499')" href="javascript:;" class="comSearchItem">100-500万</a>
							<a onclick="filterRegist(this,'500-999')" href="javascript:;" class="comSearchItem">500-1000万</a>
							<a onclick="filterRegist(this,'1000-4999')" href="javascript:;" class="comSearchItem">1000-5000万</a>
							<a onclick="filterRegist(this,'5000-0')" href="javascript:;" class="comSearchItem">5000万以上</a>
						</div>
						 <div style="clear:both"></div>
						<div class="comSearchTab">
								<div class="comSearchTag m-r pull-left">
									高级筛选
								</div>
								<div class="btn-group m-r-lg">
									<a id="industryDrop" data-toggle="dropdown" class="toggle" aria-expanded="false"> <span class="industryDesc">行业</span> <span class="caret"></span> </a>
									<ul role="menu" class="dropdown-menu">
										<li>
											<a class="industry industry-all" data-industry="0" data-key="0">
												全部
											</a>
										</li>
										<li>
											<a class="industry" data-industry="A" data-key="1">
												农、林、牧、渔业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="A" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="A" data-option="subIndustryCode" data-value="01">
														农业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="A" data-option="subIndustryCode" data-value="02">
														林业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="A" data-option="subIndustryCode" data-value="03">
														畜牧业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="A" data-option="subIndustryCode" data-value="04">
														渔业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="A" data-option="subIndustryCode" data-value="05">
														农、林、牧、渔专业及辅助性活动
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="B" data-key="2">
												采矿业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="B" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="B" data-option="subIndustryCode" data-value="06">
														煤炭开采和洗选业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="B" data-option="subIndustryCode" data-value="07">
														石油和天然气开采业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="B" data-option="subIndustryCode" data-value="08">
														黑色金属矿采选业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="B" data-option="subIndustryCode" data-value="09">
														有色金属矿采选业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="B" data-option="subIndustryCode" data-value="10">
														非金属矿采选业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="B" data-option="subIndustryCode" data-value="11">
														开采专业及辅助性活动
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="B" data-option="subIndustryCode" data-value="12">
														其他采矿业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="C" data-key="3">
												制造业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="C" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="13">
														农副食品加工业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="14">
														食品制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="15">
														酒、饮料和精制茶制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="16">
														烟草制品业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="17">
														纺织业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="18">
														纺织服装、服饰业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="19">
														皮革、毛皮、羽毛及其制品和制鞋业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="20">
														木材加工和木、竹、藤、棕、草制品业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="21">
														家具制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="22">
														造纸和纸制品业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="23">
														印刷和记录媒介复制业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="24">
														文教、工美、体育和娱乐用品制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="25">
														石油、煤炭及其他燃料加工业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="26">
														化学原料和化学制品制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="27">
														医药制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="28">
														化学纤维制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="29">
														橡胶和塑料制品业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="30">
														非金属矿物制品业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="31">
														黑色金属冶炼和压延加工业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="32">
														有色金属冶炼和压延加工业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="33">
														金属制品业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="34">
														通用设备制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="35">
														专用设备制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="36">
														汽车制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="37">
														铁路、船舶、航空航天和其他运输设备制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="38">
														电气机械和器材制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="39">
														计算机、通信和其他电子设备制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="40">
														仪器仪表制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="41">
														其他制造业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="42">
														废弃资源综合利用业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="C" data-option="subIndustryCode" data-value="43">
														金属制品、机械和设备修理业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="D" data-key="4">
												电力、热力、燃气及水生产和供应业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="D" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="D" data-option="subIndustryCode" data-value="44">
														电力、热力生产和供应业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="D" data-option="subIndustryCode" data-value="45">
														燃气生产和供应业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="D" data-option="subIndustryCode" data-value="46">
														水的生产和供应业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="E" data-key="5">
												建筑业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="E" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="E" data-option="subIndustryCode" data-value="47">
														房屋建筑业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="E" data-option="subIndustryCode" data-value="48">
														土木工程建筑业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="E" data-option="subIndustryCode" data-value="49">
														建筑安装业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="E" data-option="subIndustryCode" data-value="50">
														建筑装饰、装修和其他建筑业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="F" data-key="6">
												批发和零售业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="F" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="F" data-option="subIndustryCode" data-value="51">
														批发业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="F" data-option="subIndustryCode" data-value="52">
														零售业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="G" data-key="7">
												交通运输、仓储和邮政业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="G" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="G" data-option="subIndustryCode" data-value="53">
														铁路运输业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="G" data-option="subIndustryCode" data-value="54">
														道路运输业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="G" data-option="subIndustryCode" data-value="55">
														水上运输业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="G" data-option="subIndustryCode" data-value="56">
														航空运输业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="G" data-option="subIndustryCode" data-value="57">
														管道运输业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="G" data-option="subIndustryCode" data-value="58">
														多式联运和运输代理业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="G" data-option="subIndustryCode" data-value="59">
														装卸搬运和仓储业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="G" data-option="subIndustryCode" data-value="60">
														邮政业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="H" data-key="8">
												住宿和餐饮业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="H" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="H" data-option="subIndustryCode" data-value="61">
														住宿业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="H" data-option="subIndustryCode" data-value="62">
														餐饮业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="I" data-key="9">
												信息传输、软件和信息技术服务业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="I" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="I" data-option="subIndustryCode" data-value="63">
														电信、广播电视和卫星传输服务
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="I" data-option="subIndustryCode" data-value="64">
														互联网和相关服务
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="I" data-option="subIndustryCode" data-value="65">
														软件和信息技术服务业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="J" data-key="10">
												金融业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="J" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="J" data-option="subIndustryCode" data-value="66">
														货币金融服务
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="J" data-option="subIndustryCode" data-value="67">
														资本市场服务
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="J" data-option="subIndustryCode" data-value="68">
														保险业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="J" data-option="subIndustryCode" data-value="69">
														其他金融业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="K" data-key="11">
												房地产业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="K" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="K" data-option="subIndustryCode" data-value="70">
														房地产业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="L" data-key="12">
												租赁和商务服务业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="L" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="L" data-option="subIndustryCode" data-value="71">
														租赁业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="L" data-option="subIndustryCode" data-value="72">
														商务服务业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="M" data-key="13">
												科学研究和技术服务业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="M" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="M" data-option="subIndustryCode" data-value="73">
														研究和试验发展
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="M" data-option="subIndustryCode" data-value="74">
														专业技术服务业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="M" data-option="subIndustryCode" data-value="75">
														科技推广和应用服务业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="N" data-key="14">
												水利、环境和公共设施管理业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="N" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="N" data-option="subIndustryCode" data-value="76">
														水利管理业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="N" data-option="subIndustryCode" data-value="77">
														生态保护和环境治理业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="N" data-option="subIndustryCode" data-value="78">
														公共设施管理业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="N" data-option="subIndustryCode" data-value="79">
														土地管理业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="O" data-key="15">
												居民服务、修理和其他服务业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="O" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="O" data-option="subIndustryCode" data-value="80">
														居民服务业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="O" data-option="subIndustryCode" data-value="81">
														机动车、电子产品和日用产品修理业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="O" data-option="subIndustryCode" data-value="82">
														其他服务业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="P" data-key="16">
												教育
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="P" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="P" data-option="subIndustryCode" data-value="83">
														教育
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="Q" data-key="17">
												卫生和社会工作
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="Q" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="Q" data-option="subIndustryCode" data-value="84">
														卫生
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="Q" data-option="subIndustryCode" data-value="85">
														社会工作
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="R" data-key="18">
												文化、体育和娱乐业
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="R" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="R" data-option="subIndustryCode" data-value="86">
														新闻和出版业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="R" data-option="subIndustryCode" data-value="87">
														广播、电视、电影和录音制作业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="R" data-option="subIndustryCode" data-value="88">
														文化艺术业
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="R" data-option="subIndustryCode" data-value="89">
														体育
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="R" data-option="subIndustryCode" data-value="90">
														娱乐业
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="S" data-key="19">
												公共管理、社会保障和社会组织
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="S" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="S" data-option="subIndustryCode" data-value="91">
														中国共产党机关
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="S" data-option="subIndustryCode" data-value="92">
														国家机构
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="S" data-option="subIndustryCode" data-value="93">
														人民政协、民主党派
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="S" data-option="subIndustryCode" data-value="94">
														社会保障
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="S" data-option="subIndustryCode" data-value="95">
														群众团体、社会团体和其他成员组织
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="S" data-option="subIndustryCode" data-value="96">
														基层群众自治组织及其他组织
													</a>
												</li>
											</ul>
										</li>
										<li>
											<a class="industry" data-industry="T" data-key="20">
												国际组织
											</a>
											<ul role="menu" class="dropdown-menu dropdown-menu-right subindustryBox" style="left: 100%;top: 0;margin-top: -1px;margin-left: -1px;min-width: 260px">
												<li>
													<a class="subindustry subindustry-all" data-industry="T" data-option="subIndustryCode" data-value="0">
														全部
													</a>
												</li>
												<li>
													<a class="subindustry" data-industry="T" data-option="subIndustryCode" data-value="97">
														国际组织
													</a>
												</li>
											</ul>
										</li>
									</ul>
								</div>
							</div>
					</section>
					<!--
                    	作者：offline
                    	时间：2017-12-27
                    	描述：图表
                    -->
					<div id="comCharts" class="comCharts">
					</div>
					<!--
                    	作者：offline
                    	时间：2017-12-27
                    	描述：列表
                    -->
					<div id="comTable"></div>
				</div>
			</div>
		</div>
	
</body>
</html>
	<script src="jquery/jquery.js"></script>
	<script src="bootstrap/js/bootstrap.js"></script>
<script type="text/javascript" src="http://api.map.baidu.com/api?v=2.0&ak=Dpf3hWG5HbA6doMl4xKidow8eIc8CabH"></script>
<!--加载鼠标绘制工具-->
	<script type="text/javascript" src="http://api.map.baidu.com/library/DrawingManager/1.4/src/DrawingManager_min.js"></script>
	<script type="text/javascript" src="http://api.map.baidu.com/library/SearchInfoWindow/1.5/src/SearchInfoWindow_min.js"></script>
<script type="text/javascript">
	//常量 
	var pointCollection = null;
	
	var geotable_id = 182091;
	var ak = "Dpf3hWG5HbA6doMl4xKidow8eIc8CabH";
	var center = null;
	var radius = null;
	var search = "企业";
	var types,entType,registered,industry = [];
	var over = null;
	var marker;
	
	// 百度地图API功能
	var map = new BMap.Map("allmap", {enableMapClick: false}); // 创建地图实例
	
	//var point = new BMap.Point(116.403694, 39.927552); // 创建点坐标    map.centerAndZoom(point, 12); 
	map.centerAndZoom("武清区", 12); // 初始化地图，设置中心点坐标和地图级别
	map.enableScrollWheelZoom();//开启鼠标滚轮缩放功能。仅对PC上有效
	map.enableKeyboard(); //键盘方向键缩放事件    
	map.enableContinuousZoom(); // 开启连续缩放效果    
	map.enableInertialDragging();　// 开启惯性拖拽效果     
	getBoundary(null);
	//行政区域划分
	function getBoundary(boundary){       
		if(boundary == "" || boundary == null){
			boundary = "天津市武清区"
		}
		var bdary = new BMap.Boundary();
		bdary.get(boundary, function(rs){       //获取行政区域
			map.clearOverlays();        //清除地图覆盖物       
			var count = rs.boundaries.length; //行政区域的点有多少个
			if (count === 0) {
				alert('未能获取当前输入行政区域');
				return ;
			}
          	var pointArray = [];
			for (var i = 0; i < count; i++) {
				var ply = new BMap.Polygon(rs.boundaries[i], {strokeWeight: 2, strokeColor: "#ff0000"}); //建立多边形覆盖物
				map.addOverlay(ply);  //添加覆盖物
				pointArray = pointArray.concat(ply.getPath());
			}    
		});   
	}
	
	
	var options = {
		//结果呈现设置
		renderOptions: {
			map: map,
			autoViewport: false,//检索结束后是否自动调整地图视野
			selectFirstResult: false,
			
		},
		//每页 检索 条数
		pageCapacity:12,
		//检索完成后的回调函数
		onSearchComplete: function(results) {
			if(results != null){
				//1.展示右侧列表
				if($('#sth').attr('class') == 'sth sth-off acction-right') {
					popLeft();
				}
				//2.获取总数
				if(results.WA*1 > 1000){
					$("#countEnt").text("共查询到 : "+1000 +"+  家企业");
				}else{
					$("#countEnt").text("共查询到 : "+results.WA +" 家企业");
				}
				//3.添加假数据点
				if(results.radius != null){
					generatePoints(results.getPageIndex()+1,results.WA,results.center,results.radius);
				}
				renderMap(results.getPageIndex()+1,results.$Q,results.WA,results.yr);
			}
		},
	}
	
	function renderMap (index,size,count,results){
		$("#comTable").empty();
		if (results.length == 0) {
            $('#comTable').append('<p style="border-top:1px solid #DDDDDD;padding-top:10px;text-align:center;text-align:center;font-size:18px;" class="text-warning">抱歉，没有找到您想要的企业信息，请重新查询</p>');
            return;
    	}else{
    		$('#comTable').append("<div class='table-responsive'> <table class='table table-bordered' width='100%' cellspacing='0'> <thead> <tr> <th style='text-align: center; width: 60px;'>&nbsp;</th><th >企业名称</th> <th width='100px'>法人代表</th><th width='150px'>成立日期</th><th width='200px'>企业类型</th></tr> </thead> <tbody id='tbody'></tbody> </table> </div>"
    							+"<div id='paging' class='paging' style='display: block;'> <ul id='pagination'  style='float: left;margin:-10px 10px;' class='pagination'></ul><span style='float: right;margin:0px 10px;' id='pageInfo'>当前1/10页</span> </div>");
     		for (var i = 0; i < results.length; i++) {
     			var url = "http://api.map.baidu.com/geodata/v3/poi/detail?";
     			$.ajax({type:"get",
url:url,
     				data:{
     					geotable_id:geotable_id,
     					ak:ak,
     					id:results[i].uid,
     				},
     				dataType: "jsonp",
     				success:function(data){
     					if(data != null ){
     						var poi = data.poi;
     						var types = "";
     						//onclick = \"locateMaker(\'"+poi.location[0]+"\',\'"+poi.location[1]+"\',\'"+poi.title+"\',\'"+poi.address+"\',\'"+ poi.operationScope +"\')\" 
     						if(poi.types == 1){
     							types = "<span class='label label-primary'>注册</span>"
     						}else{
     							types = "<span class='label label-warning'>注销</span>"
     						}
     						$('#tbody').append("<tr onclick='locateMaker("+poi.location[0]+","+poi.location[1]+",\""+poi.title+"\",\""+poi.address+"\",\""+poi.operationScope+"\")'  ><td style='text-align: center;'><a href = 'javascript:;'>"+types+"</a></td><td><a  target='_Blank' href='http://www.hytdata.cn/ent/search.do?key="+poi.uscc+"&type=enterprise&method=ename'>"+poi.title+"</a></td>"
     						+"<td><a  target='_Blank' href='http://www.hytdata.cn/ent/search.do?key="+poi.legalPerson+"&type=enterprise&method=partneroper'>"+poi.legalPerson+"</a></td><td>"+poi.startDate+"日</td><td>"+poi.entType+"</td></tr>");
     					}else{
     						alert("error:"+data.message);
     					}
     				},
     				error:function(e){
     					alert("Error:获取列表详细信息失败");
     				}
     			});
     			
     		}
     		if(count > size) {
				alert(count + ";"+ size +";"+(count / size));
				var TotlePages = Math.ceil(count / size);
				var PageIndex = index;
				if(count >= 1000) count = '1000+';
				$('#pageInfo').html('搜到 ' + count + ' 条记录，当前' + PageIndex + '/' + TotlePages + '页');
				$('#pagination').empty();
				if(TotlePages <= 5) {
					for(var i = 1; i <= TotlePages; i++) {
						if(i == PageIndex) {
							$('#pagination').append("<li class=\'active\'><a href=\'javascript:;\' onclick=\'goPage(" + i + ")\'>" + i + "</a></li>");
						} else {
							$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + i + ')">' + i + '</a></li>');
						}
					}
	
				} else {
					$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + 1 + ')">&laquo;</a></li>');
	
					if(PageIndex <= 3) {
						for(var i = 1; i <= 5; i++) {
							if(i == PageIndex) {
								$('#pagination').append('<li class="active"><a href="javascript:;" onclick="goPage(' + i + ')">' + i + '</a></li>');
							} else {
								$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + i + ')">' + i + '</a></li>');
							}
	
						}
	
					} else if(PageIndex >= TotlePages - 2) {
						for(var i = TotlePages - 4; i <= TotlePages; i++) {
							if(i == PageIndex) {
								$('#pagination').append('<li class="active"><a href="javascript:;" onclick="goPage(' + i + ')">' + i + '</a></li>');
							} else {
								$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + i + ')">' + i + '</a></li>');
	
							}
	
						}
	
					} else {
						$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + (PageIndex - 2) + ')">' + (PageIndex - 2) + '</a></li>');
						$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + (PageIndex - 1) + ')">' + (PageIndex - 1) + '</a></li>');
						$('#pagination').append('<li class="active"><a href="javascript:;" onclick="goPage(' + PageIndex + ')">' + PageIndex + '</a></li>');
						$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + (PageIndex + 1) + ')">' + (PageIndex + 1) + '</a></li>');
						$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + (PageIndex + 2) + ')">' + (PageIndex + 2) + '</a></li>');
	
					}
					$('#pagination').append('<li><a href="javascript:;" onclick="goPage(' + TotlePages + ')">&raquo;</a></li>');
				}
			}else{
				$('#pageInfo').html('搜到 ' + count + ' 条记录，当前 1 / 1 页');
			}
	    }
	}
	//根据坐标反向解析地址
	function locateMaker(lng,lat,name,address,operationScope) {
		map.removeOverlay(marker);
		var point = new BMap.Point(lng,lat);
		var content = '<div style="margin:0;line-height:20px;padding:2px;">地址：' +address+'</div><div style="overflow: auto; height: 53px;"> 经营范围:'+operationScope+'</div>';
		var searchInfoWindow = new BMapLib.SearchInfoWindow(map, content, {
			width: 100, // 信息窗口宽度
			height: 100, // 信息窗口高度
			panel  : "panel",         //检索结果面板
			enableAutoPan : true,     //自动平移
			title: '<span style="color:#EE7621;font-size:14px;">' + name + '</span>', // 信息窗口标题
		});
		var myIcon = new BMap.Icon("img/ioc.png", new BMap.Size(26,26),{
			anchor:new BMap.Size(12,25),
			imageSize:new BMap.Size(26,26),
		});
		marker = new BMap.Marker(point,{icon:myIcon});  // 创建标注
		map.addOverlay(marker);  // 将标注添加到地图中
		marker.setTop(true);
		searchInfoWindow.open(point);
		
	}
	
	var localSearch = new BMap.LocalSearch(map, options);//位置检索、周边检索和范围检索。
	//获取用户的地址解析。
	var geoc = new BMap.Geocoder();
	//获取用户选择的地理位置
	var cityControl = new BMap.CityListControl({
		anchor: BMAP_ANCHOR_TOP_RIGHT,
		offset: new BMap.Size(22, 15),
		onChangeSuccess: function(e) {
			console.info(e);
		}
	})
	map.addControl(cityControl);
	//添加地图缩放监听事件  改变搜索框中 地址的更改
	map.addEventListener("zoomstart", function(e) {
		if(cityControl.ej) {
			$('#di-frn em').html(cityControl.ej);
		}
	});
	//添加鼠标移动监听事件  改变搜索框中 地址的更改
	map.addEventListener("moving", function(e) {
		if(cityControl.ej) {
			$('#di-frn em').html(cityControl.ej);
		}
	});
	//鼠标双击地图时会触发此事件
	map.addEventListener("dblclick",function(e){
		geoc.getLocation(new BMap.Point(e.point.lng,e.point.lat), function(rs) {
			var addComp = rs.addressComponents;
			var addr = '';
			var ej = "";
			var j = 0;
			//	区县名称
			if(addComp.district != '' && j < 3) {
				j++;
				addr = addComp.district + addr;
				if(ej == null || ej == ""){
					ej = addComp.district;
				}
			}
			//城市名称
			if(addComp.city != '' && j < 3) {
				j++;
				addr = addComp.city + addr;
				if(ej == null || ej == ""){
					ej = addComp.city;
				}
			}
			//省份名称
			if(addComp.province != '' && j < 3) {
				j++;
				addr = addComp.province + addr;
			}
			$('#di-frn em').html(ej);
			getBoundary(addr);
		});
	});
	//添加 覆盖物 绘制工具
	var drawingManager = new BMapLib.DrawingManager(map, {
		isOpen: false, //是否开启绘制模式
		enableDrawingTool: true, //是否显示工具栏
		drawingToolOptions: {
			anchor: BMAP_ANCHOR_TOP_LEFT, //位置
			offset: new BMap.Size(20, 10), //偏离值
			scale: 1, //工具栏缩放比例
			drawingModes: [
				BMAP_DRAWING_CIRCLE
			]
		},
		circleOptions: {
            fillColor: "#87CEFA",
            strokeWeight: 1,
            fillOpacity: 0.3,
            strokeOpacity: 0.3
        }
	});
	
	//drawingManager添加事件监听函数
	drawingManager.addEventListener('circlecomplete', function(e, overlay) {
	    map.clearOverlays();//清除此覆盖物
		map.addOverlay(overlay);//向地图中添加单个覆盖物时会触发此事件		
		radius = parseInt(e.getRadius());
		center = e.getCenter();
		drawingManager.close();
		over = overlay;
		searchByCondition()
		startSearch(center,radius);
	});
	
	//列表区域中:当前圈选区域的展示
	function startSearch(center,radius) {
		//对指定的坐标点进行反地址解析
		geoc.getLocation(center, function(rs) {
			var addComp = rs.addressComponents;
			var addr = '';
			var boundary = "";
			var j = 0;
			//门牌号码
			if(addComp.streetNumber != '') {
				addr = addComp.streetNumber + addr;
				j++;
			}
			//	街道名称
			if(addComp.street != '') {
				addr = addComp.street + addr;
				j++;
			}
			//	区县名称
			if(addComp.district != '' && j < 3) {
				addr = addComp.district + addr;
				j++;
				boundary = addComp.district + addr;
			}
			//城市名称
			if(addComp.city != '' && j < 3) {
				addr = addComp.city + addr;
				j++;
				boundary = addComp.city + addr;
			}
			//省份名称
			if(addComp.province != '' && j < 3) {
				addr = addComp.province + addr;
				j++;
				boundary = addComp.province + addr;
			}
	
			if(addr == '') {
				addr = '未知地点';
			}
			$('#comArea').html(addr);
			if(radius > 1000) {
				$('#comRadius').html('附近 ' + parseInt((radius / 1000)) + ' KM 以内企业');
			} else {
				$('#comRadius').html('附近 ' + radius + ' M 以内');
			}
		});
	}
	
	$('#sth').click(function() {
		if($('#sth').attr('class') == 'sth sth-on acction-left') {
			popRight();
		} else {
			popLeft();
		}
	});
	function popLeft() {
		$('#sth').attr('class', 'sth sth-on acction-left');
		$('#sth').children("i").attr("class","arrow-left")
		$('#companyList').attr('class', 'companyList acction-left').css("display","block");
		$('#ditu-dao').attr('class', 'ditu-dao acction-left');
		map.panBy(-450, 0)
		setTimeout(function() {
			$('#allmap').css('width', 'calc(100% - 800px)');
		}, 600);
	}
	function popRight() {
		$('#sth').attr('class', 'sth sth-off acction-right');
		$('#sth').children("i").attr("class","arrow-right")
		$('#companyList').attr('class', 'companyList acction-right').css("display","none");
		$('#ditu-dao').attr('class', 'ditu-dao acction-right');
		map.panBy(450, 0)
		$('#allmap').css('width', '100%');
	}
	
	//点击搜索按钮 后执行操作
	$('#rig-search').click(function() {
		searchKey();
	});
	//回车确认键搜索 后执行操作
	$('#scity').bind('keypress', function(event) {
		if(event.keyCode == "13") {
			searchKey()
		}
	});
	function searchKey() {
		if($('#scity').val() == '') {
			faldia({
				'content': '请输入关键词'
			});
			return;
		}
		if($('#sth').attr('class') == 'sth sth-off acction-right') {
			popLeft();
		}
		search = $('#scity').val();
		searchByCondition();
	}


	//向地图 添加假数据点
	var points = []; // 添加海量点数据
	var options = {
		size: BMAP_POINT_SIZE_SMALL,
		color: '#FF7256'
	}

	function generatePoints(pageNum,count,center,radius) {
		if(pageNum == 0) {
			points = [];
			var length = 0;
			if(count > 10 && count <= 30) {
				length = count - 10;
			} else if(count > 30 && count < 200) {
				length = 20 + (count - 30) / 5
			} else if(count >= 200) {
				length = 60;
			}
			for(var i = 0; i < length; i++) {
				var ax = Math.random() * 360;
				var ra = Math.random() * radius;
				var point = new BMap.Point(center.lng + ra * Math.sin(ax) * 0.0000088, center.lat + ra * Math.cos(ax) * 0.0000088);
				points.push(point);
			}
		}
		pointCollection = new BMap.PointCollection(points, options);
		pointCollection.addEventListener('click', function(e) {
			//alert('单击点的坐标为：' + e.point.lng + ',' + e.point.lat);  // 监听点击事件
		});
		map.addOverlay(pointCollection);
	}
	
	/* 右侧列表区*/
	//注册资本
	function filterType(obj,value) {
		$(obj).parent().children().removeClass('active');
		$(obj).addClass('active');
		types = [];
		if(value != "" && value != null){
			types.push("types");
			types.push(value);
		}
		searchByCondition();
	}
	function filterEntType(obj, value) {
		$(obj).parent().children().removeClass('active');
		$(obj).addClass('active');
		entType = [];
		if(value != "" ){
			entType.push("entType");
			entType.push(value);
		}
		searchByCondition();
	}
	//注册资本
	function filterRegist(obj,value) {
		$(obj).parent().children().removeClass('active');
		$(obj).addClass('active');
		registCapiBegin = value.split('-')[0]*1000;
		registCapiEnd = value.split('-')[1]*1000;
		if(value.split('-')[0] == 0) {
			registCapiBegin = '';
		}
		if(value.split('-')[1] == 0) {
			registCapiEnd = '';
		}
		registered = [];
		if(registCapiBegin == "" && registCapiEnd == ""){
		}else{
			registered.push("registered");
			registered.push(registCapiBegin+","+registCapiEnd);
		}
		searchByCondition();
	}
	//行业
	$('.industry').on('click', function(e) {
		industryCode = $(this).attr('data-industry');
		if(industryCode == '0') {
			industryCode = '';
			$('.industryDesc').text('行业');
			$('#industryDrop').parent().removeClass('open');
			
			if($('#scity').val() != null && $('#scity').val() != ""){
				scity = $('#scity').val();
			}
		}else{
			$('.industryDesc').text($(this).text());
			$('#industryDrop').parent().removeClass('open');
		}
		industry = [];
		if(industryCode != ""){
			industry.push("industry");
			industry.push(industryCode);
		}
		searchByCondition();
	});
	
	//跳转页面
	function goPage(p) {
		localSearch.gotoPage(p*1-1);
	}
	function searchByCondition(){
		var filter = [];
		var keyWord = [];
		keyWord.push(search);
		if(types != null && types.length == 2){
			filter.push(types[0]+":"+types[1]);
		}
		if(registered != null && registered.length == 2){
			filter.push(registered[0]+":"+registered[1]);
		}
		if(entType != null && entType.length == 2){
			keyWord.push(entType[1]);
		}
		if(industry != null && industry.length == 2){
			keyWord.push(industry[1]);
		}
		
		if(center!= null && radius != null){
			map.clearOverlays();
			map.addOverlay(over);//向地图中添加单个覆盖物时会触发此事件		
			localSearch.searchNearby(keyWord, center, radius,{
				customData: {
					geotableId: geotable_id,
					filter:filter.join('|'),
				}
			});
		}else{
			map.clearOverlays();
			localSearch.search(keyWord, {
				customData: {
					geotableId: geotable_id,
					filter:filter.join('|'),
				}
			});
		}
	}
	/*$('.subindustry').on('click', function(e) {

		map.clearOverlays();
		var subindustryDesc = $.trim($(this).text());
		var industryDesc;
		var desc;
		//行业父类
		industryCode = $(this).attr('data-industry');
		$('.industry').each(function() {
			if($(this).attr('data-industry') == industryCode) {
				$(this).attr('data-option', 'industryCode');
				$(this).attr('data-value', industryCode);
				industryDesc = parseInt($(this).attr('data-key')) > 0 ? $.trim($(this).text()) : '行业';
			}
		});
		desc = parseInt($(this).attr('data-value')) > 0 ? subindustryDesc : industryDesc;
		$('.industryDesc').text(desc);
		//行业子类

		subIndustryCode = parseInt($(this).attr('data-value'))
		if(subIndustryCode == 0) {
			subIndustryCode = '';
		}
		$('#industryDrop').parent().removeClass('open');
		if(searchType == '') {
			return;
		}
	});*/
	$(".operating-state-content-more").click(function(){
		 $(this).siblings(".search-range-content").css("height") == "38px"?$(this).siblings(".search-range-content").css("height","auto"):$(this).siblings(".search-range-content").css("height","38px");
	 });
	
	$(window).resize(function() {
	 	var height =  document.innerHeight;
	});
</script>