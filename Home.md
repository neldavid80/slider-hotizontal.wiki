<xsl:stylesheet xmlns:x="http://www.w3.org/2001/XMLSchema" xmlns:d="http://schemas.microsoft.com/sharepoint/dsp" version="1.0" exclude-result-prefixes="xsl msxsl ddwrt" xmlns:ddwrt="http://schemas.microsoft.com/WebParts/v2/DataView/runtime" xmlns:asp="http://schemas.microsoft.com/ASPNET/20" xmlns:__designer="http://schemas.microsoft.com/WebParts/v2/DataView/designer" xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:msxsl="urn:schemas-microsoft-com:xslt" xmlns:SharePoint="Microsoft.SharePoint.WebControls" xmlns:ddwrt2="urn:frontpage:internal">
	<xsl:include href="/_layouts/15/xsl/main.xsl"/> 
	<xsl:output method="html" indent="no"/> 
	<xsl:decimal-format NaN=""/> 
		<xsl:param name="dvt_apos">&apos;</xsl:param>
		<xsl:param name="WebUrl"/>
		<xsl:param name="Rows" select="/dsQueryResponse/Rows/Row"/>
		<xsl:variable name="dvt_1_automode">0</xsl:variable>
		<xsl:template match="/" xmlns:x="http://www.w3.org/2001/XMLSchema" xmlns:d="http://schemas.microsoft.com/sharepoint/dsp" xmlns:asp="http://schemas.microsoft.com/ASPNET/20" xmlns:__designer="http://schemas.microsoft.com/WebParts/v2/DataView/designer" xmlns:SharePoint="Microsoft.SharePoint.WebControls"> 
			<xsl:call-template name="body"/>
	</xsl:template>
		<xsl:template name="body">
			<xsl:variable name="dvt_RowCount" select="count($Rows)"/>
			<xsl:variable name="dvt_IsEmpty" select="$dvt_RowCount = 0"/>
			<xsl:variable name="dummy"/>
			<section class="regular slider">
				<xsl:choose> 
					<xsl:when test="$dvt_IsEmpty">
						<xsl:call-template name="empty"/>
				</xsl:when> 
					<xsl:otherwise>					   		
						<xsl:apply-templates select="$Rows" mode="item"/>											
				</xsl:otherwise>				
				</xsl:choose>	
		</section>
	</xsl:template>
		<xsl:template match="Row" mode="item">
		<div>
			<div class="PrincipalNews">
					<div class="ImageNews imagenOpa zoom">
						<xsl:choose>
    						<xsl:when test="string-length(@Link) != 0">
        					<a href="{@Link}"><img class="ms-rteStyle-ImgResponsive imagenOpa zoom" border="0" src="{@Imagen}" />  </a> 
        					</xsl:when>
    						<xsl:otherwise>
        					<a href="{concat(@FileDirRef,'/DispNews.aspx?ID=',@ID)}"><img class="ms-rteStyle-ImgResponsive imagenOpa zoom" border="0" src="{@Imagen}" />  </a>
        					</xsl:otherwise>
						</xsl:choose>

						
					 </div>
					<div class ="TitleNews">
						<xsl:choose>
    						<xsl:when test="string-length(@Link) != 0">
        					<a href="{@Link}"><xsl:value-of select="@Title"/> </a>
    					</xsl:when>
    						<xsl:otherwise>
        					<a href="{concat(@FileDirRef,'/DispNews.aspx?ID=',@ID)}"><xsl:value-of select="@Title"/> </a>
				   		 </xsl:otherwise>
						</xsl:choose>
					</div>
		</div>
		</div>
	</xsl:template> 
		<xsl:template name="empty"> 
			<xsl:variable name="dvt_ViewEmptyText">No hay una noticia publicada</xsl:variable>
			 <div class="empty">
				<xsl:value-of select="$dvt_ViewEmptyText"/> 
			 </div> 
	 </xsl:template>
 </xsl:stylesheet>
	