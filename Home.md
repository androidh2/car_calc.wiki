Welcome to the car_calc wiki!

    Public Function MFGetLogFilePath() As String

        Dim filePath As String = System.IO.Path.Combine("E:\VB\", System.Environment.UserName, "Setting4Log.xml")
        Dim xmlDoc As New System.Xml.XmlDocument
        Call xmlDoc.Load(filePath)
        Dim xRoot As System.Xml.XmlElement = xmlDoc.DocumentElement
        Dim xmlNodeList As System.Xml.XmlNodeList = xRoot.GetElementsByTagName("FILE")
        Return xmlNodeList.Item(0).FirstChild.Value

    End Function