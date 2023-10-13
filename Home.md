//    internal class Displacementc
//    {

//        #region Internal Methods

//        #region Calculate Offset
//        internal static PointD CalculateOffset(PointD previousLocation, PointF mouseLocation)     //--- Repair this methods ----
//        {
//            double ptx = Math.Abs(previousLocation.X - mouseLocation.X);
//            double pty = Math.Abs(previousLocation.Y - mouseLocation.Y);
//            return new PointD(ptx, pty);
//        }
//        #endregion

//        #region Desplacement Arist
//        internal static LengthLine DisplacementArist(PointD location, LengthLine lengthLine)     //----- Modification in parameter ---- Aristc -- Se le esta inyectando el nuevo point 
//        {
//            PointD previosLocation = lengthLine.PointCenter; 
//            double angle = lengthLine.Angle;                      
//            double space = lengthLine.Space;
//            double anglectrl = Math.Round(Math.Abs(angle)); 
           

//            double deltaX = location.X - previosLocation.X; 
//            double deltaY = location.Y - previosLocation.Y;

//            if (anglectrl == 0 || anglectrl == Math.Round(Math.PI) || anglectrl == Math.Round(2 * Math.PI))  
//            {
//                if (Math.Abs(deltaY) > 0)
//                {
//                    if (anglectrl <= 0)
//                    {
//                        space = space - deltaY;
//                    }
//                    else
//                    space = space + deltaY;
//                }
//                lengthLine.Space = space;    
//                lengthLine.UpdateLengthLine();      
//                return lengthLine;                  
//            }

//            if (anglectrl == (Math.Round(Math.PI / 2)) || anglectrl == Math.Round((3 * Math.PI / 2))) 
//            {
//                if (Math.Abs(deltaX) > 0)
//                {

//                    if (angle <= 0)   
//                    {
//                        space = space - deltaX;
//                    }
//                    else
//                    space = space + deltaX;
//                }

//                lengthLine.Space = space;
//                lengthLine.UpdateLengthLine();       
//                return lengthLine;
//            }

//            else
//            {
//                if (Math.PI/2 < angle && angle < Math.PI)
//                {
//                    space = space + deltaY; 
//                }
//                else if (angle >= 0)
//                {
//                    space = space + deltaX; 
//                }
//                else if (-(Math.PI) < angle && angle < -(Math.PI/2))
//                {
//                    space = space - deltaX;     
//                }
//                else
//                {
//                    space = space - deltaY;  
//                }

//                lengthLine.Space = space;
//                lengthLine.UpdateLengthLine();   
//                return lengthLine;
//            }
//        }
//        #endregion

//        #region Move Figure
//        internal static List<PointD> Movefigure(PointD displacement, List<PointD> pointsFig)
//        {
//            List<PointD> newPoints = new List<PointD>();
//            double deltaX = 0;
//            double deltaY = 0;

//            foreach (PointD point in pointsFig)
//            {
//                deltaX = point.X + displacement.X;
//                deltaY = point.Y + displacement.Y;
//                newPoints.Add(new PointD(deltaX, deltaY));
//            }

//            return newPoints;
//;        }
//        #endregion

//        #region Determine dicrecion (Inactive)

//        /*
//         * Si una recta tiene una pendiente m , entonces la pendiente perpendicular es -1/m
//         */

//        //internal static dynamic[] DetermineDirection (List<PointF> points, MouseEventArgs e, PointF previousLocation, float angler)
//        //{
//        //    float deltaY = e.Y  - previousLocation.Y;   
//        //    float deltaX = e.X - previousLocation.X;

//        //    double angle = angler;
//        //    angle = Math.Round(angle, 4);


//        //    if (angle == Math.Round(2 * Math.PI, 4) || angle == 0 || angle == Math.Round(Math.PI, 4))  //--- Horizontal ----
//        //    {
//        //        dynamic[] DataReturn = new dynamic[2];
//        //        if (Math.Abs(deltaX) > 0)
//        //        {
//        //            previousLocation = e.Location;
//        //            PointF displacement = new PointF(deltaX, 0f);
//        //            List<PointF> newPoints = Movefigure(displacement, points);

//        //            DataReturn[0] = newPoints;
//        //            DataReturn[1] = previousLocation;
//        //        }
//        //        return DataReturn;
//        //    }

//        //    if (angle == (Math.Round(Math.PI/2, 4)) || angle == Math.Round((3*Math.PI/2), 4))         //----- Vertical -----
//        //    {
//        //        dynamic[] DataReturn = new dynamic[2];
//        //        if (Math.Abs(deltaY) > 0)
//        //        {
//        //            previousLocation = e.Location;
//        //            PointF displacement = new PointF(0f, deltaY);
//        //            List<PointF> newPoints = Movefigure(displacement, points);

//        //            DataReturn[0] = newPoints;
//        //            DataReturn[1] = previousLocation;
//        //        }
//        //        return DataReturn;
//        //    }

//        //    else                                                       //--- Omnidirecctional --------
//        //    {
//        //        dynamic[] DataReturn = new dynamic[2];
//        //        return DataReturn;
//        //    }

//        //}
//        #endregion

//        #region Determine Moviment (code Help)

//        //internal static void DetermineMoviment(States state, MouseEventArgs e)
//        //{
//        //    float deltaY = e.Y - state.prevLoctonVertexBorder.Y;
//        //    float deltaX = e.X - state.prevLoctonVertexBorder.X;
//        //    int IdvertBorder = state.vertexBorder.Id;

//        //    if (IdvertBorder == 3 || IdvertBorder == 7)
//        //    {
//        //        if (Math.Abs(deltaX) > 0)
//        //        {
//        //            state.prevLoctonVertexBorder = e.Location;
//        //            PointF displacement = new PointF(deltaX, 0f);
//        //            List<PointF> newPoints = Movefigure(displacement, state.areac.Points);
//        //            state.areac.Points = newPoints;
//        //            state.pictureBox.Refresh();
//        //        }
//        //    }

//        //    if (IdvertBorder == 1 || IdvertBorder == 5)
//        //    {
//        //        if (Math.Abs(deltaY) > 0)
//        //        {
//        //            state.prevLoctonVertexBorder = e.Location;
//        //            PointF displacement = new PointF(0f, deltaY);
//        //            List<PointF> newPoints = Movefigure(displacement, state.areac.Points);
//        //            state.areac.Points = newPoints;
//        //            state.pictureBox.Refresh();
//        //        }
//        //    }

//        //    if (IdvertBorder == 0 || IdvertBorder == 2 || IdvertBorder == 4 || IdvertBorder == 6)
//        //    {
//        //        state.prevLoctonVertexBorder = e.Location;

//        //        PointF displacement = new PointF(deltaX, deltaY);
//        //        List<PointF> newPoints =Movefigure(displacement, state.areac.Points);
//        //        state.areac.Points = newPoints;
//        //        state.pictureBox.Refresh();
//        //    }

//        //}
//        #endregion

//        #endregion
//    }








    //internal class ElementsCollection     //--- La nueva implementacion de esta clase sera estatica ---
    //{
    //    #region Fields
    //    #endregion

    //    #region Properties
    //    public static List<Straight> Straights { get; } = new List<Straight>();
    //    public static List<LengthLine> LengthLines { get; } = new List<LengthLine>();
    //    public static List<Vertex> Vertexs { get; } = new List<Vertex>(); 
    //    public static List<Polygon> Polygons { get;} = new List<Polygon>();
    //    public static List<Area> Areas { get; } = new List<Area>();
    //    public static List<Rackc> Racks { get; } = new List<Rackc>();
    //    public static List<Grid> Grids { get; } = new List<Grid>();
    //    public static List<ObjectElement> ObjectElements { get;} = new List<ObjectElement>();
    //    #endregion

    //    #region Internal Methods

    //    #region BringFront
    //    internal static void BringFront(object sender ,Area areaCurrnt)  //--- Delegate to other method ---
    //    {
    //        List<Area> areas = Areas;                        //--- Parameter Method ---   
    //        if (areas.Count() > 0)
    //        {
    //            areas.Remove(areaCurrnt);
    //            areas.Add(areaCurrnt);  
    //        }
    //    }
    //    #endregion

    //    #region SendBack
    //    internal static void SendBack(object sender, Area areaCurrnt)    //---- Delegate to other class ---
    //    {
    //        List<Area> areas = Areas; 

    //        if (areas.Count() > 1)
    //        {
    //            areas.Remove(areaCurrnt);
    //            areas.Insert(0, areaCurrnt);
    //        }
    //    }
    //    #endregion

    //    #region PositionerArea
    //    internal static void PositionerArea(object sender, Area[] areasArry)  //---- Delegate to other class ---
    //    {

    //        List<Area> areas = Areas;
    //        int index = areas.IndexOf(areasArry[1]); 

    //        if(areas.Count() > 1)
    //        {
    //            areas.Remove(areasArry[0]);
    //            areas.Insert(index, areasArry[0]); 
    //        }
    //    }
    //    #endregion

    //    #region Loggin Elements
    //    internal static void LogginElemet(ObjectElement element) 
    //    {
    //        ObjectElements.Add(element);

    //        if (element is Straight) 
    //        {
    //            Straights.Add( (Straight)element); 
    //        }
    //        if (element is LengthLine)
    //        {
    //            LengthLines.Add((LengthLine)element);
    //        }
    //        if (element is Vertex)
    //        {
    //            Vertexs.Add((Vertex)element);
    //        }
    //        if (element is Polygon)
    //        {
    //            Polygons.Add((Polygon)element);
    //        }
    //        if (element is Area)
    //        {
    //            Areas.Add((Area)element);
    //        }
    //        if (element is Rackc)
    //        {
    //            Racks.Add((Rackc)element);
    //        }

    //    }
    //    #endregion

    //    #endregion

    //    #region Private Methods

    //    #endregion
    //}








        //internal class ElementsCollection     //--- La nueva implementacion de esta clase sera estatica ---
    //{
    //    #region Fields
    //    #endregion

    //    #region Properties
    //    public static List<Straight> Straights { get; } = new List<Straight>();
    //    public static List<LengthLine> LengthLines { get; } = new List<LengthLine>();
    //    public static List<Vertex> Vertexs { get; } = new List<Vertex>(); 
    //    public static List<Polygon> Polygons { get;} = new List<Polygon>();
    //    public static List<Area> Areas { get; } = new List<Area>();
    //    public static List<Rackc> Racks { get; } = new List<Rackc>();
    //    public static List<Grid> Grids { get; } = new List<Grid>();
    //    public static List<ObjectElement> ObjectElements { get;} = new List<ObjectElement>();
    //    #endregion

    //    #region Internal Methods

    //    #region BringFront
    //    internal static void BringFront(object sender ,Area areaCurrnt)  //--- Delegate to other method ---
    //    {
    //        List<Area> areas = Areas;                        //--- Parameter Method ---   
    //        if (areas.Count() > 0)
    //        {
    //            areas.Remove(areaCurrnt);
    //            areas.Add(areaCurrnt);  
    //        }
    //    }
    //    #endregion

    //    #region SendBack
    //    internal static void SendBack(object sender, Area areaCurrnt)    //---- Delegate to other class ---
    //    {
    //        List<Area> areas = Areas; 

    //        if (areas.Count() > 1)
    //        {
    //            areas.Remove(areaCurrnt);
    //            areas.Insert(0, areaCurrnt);
    //        }
    //    }
    //    #endregion

    //    #region PositionerArea
    //    internal static void PositionerArea(object sender, Area[] areasArry)  //---- Delegate to other class ---
    //    {

    //        List<Area> areas = Areas;
    //        int index = areas.IndexOf(areasArry[1]); 

    //        if(areas.Count() > 1)
    //        {
    //            areas.Remove(areasArry[0]);
    //            areas.Insert(index, areasArry[0]); 
    //        }
    //    }
    //    #endregion

    //    #region Loggin Elements
    //    internal static void LogginElemet(ObjectElement element) 
    //    {
    //        ObjectElements.Add(element);

    //        if (element is Straight) 
    //        {
    //            Straights.Add( (Straight)element); 
    //        }
    //        if (element is LengthLine)
    //        {
    //            LengthLines.Add((LengthLine)element);
    //        }
    //        if (element is Vertex)
    //        {
    //            Vertexs.Add((Vertex)element);
    //        }
    //        if (element is Polygon)
    //        {
    //            Polygons.Add((Polygon)element);
    //        }
    //        if (element is Area)
    //        {
    //            Areas.Add((Area)element);
    //        }
    //        if (element is Rackc)
    //        {
    //            Racks.Add((Rackc)element);
    //        }

    //    }
    //    #endregion

    //    #endregion

    //    #region Private Methods

    //    #endregion
    //}





    //internal class Grid
    //{

    //    #region Fields
    //    private List<PointF> points = new List<PointF>();
    //    #endregion

    //    #region Properties 
    //    public int NameId { get; set; }
    //    public string Name { get; set; }    
    //    public StyleGrid Style { get; set;}
    //    #endregion

    //    #region Constructor
    //    public Grid()
    //    {
    //        Style = new StyleGrid();    
    //    }
    //    #endregion

    //    #region Internla Methods
        
    //    #endregion

    //    #region Private Methods
    //    private void CreateInfoBox(PointF location)
    //    {
            
            
            
    //        //InfoBox infoText = new InfoBox();
    //    }
    //    #endregion

    //}






        ////#region Delegates
    ////internal delegate void DelegateButton(object sender,  EventArgs e);
    ////internal delegate void DelegateOneArea(Areac area);
    ////internal delegate void DelegateTwoArea(Areac areaCrrnt, Areac areaRef);
    ////#endregion

    //internal delegate void EventHandlerPostion(object sender, ContextMenuStrip menu, Panel panel, Area[] areaArry);

    //internal class HandlersEvent 
    //{

    //    internal event EventHandler<Area> HandlerFront;
    //    internal event EventHandler<Area> HandlerBack;
    //    internal event EventHandler<Area[]> HandlerPosition;

    //    internal event EventHandlerPostion EventHandlerPosition;

    //    public void FirePosArea(ContextMenuStrip menu, Panel panel, Area[] elements)
    //    {
    //        if(menu != null && elements != null)
    //        {
    //            EventHandlerPosition.Invoke(this, menu, panel, elements);
    //        }
    //    }

    //    public void FireFrontArea(Area element)     //----- En vez de considerar el caso especifico de un Area, consideraremos la interfaz --- 
    //    {
    //        if (element != null)
    //        {
    //            HandlerFront.Invoke(this,element);     //---- Cambiar los parametros de hanldler ----
    //        }
    //    }

    //    public void FireBackArea(Area element)
    //    {
    //        if (element != null)
    //        {
    //            HandlerBack.Invoke(this,element);
    //        }
    //    }


    //    public void FirePositionArea(Area[] element)
    //    {
    //        if (element != null)
    //        {
    //            HandlerPosition.Invoke(this, element);
    //        }
    //    }


    //}












    //internal class InfoBox : Polygon
    //{

    //    #region Fields
    //    #endregion

    //    #region Properites
    //    public double Width { get { return this.GraphcsPath.GetBounds().Width; } set { } }  
    //    public double Height { get {return this.GraphcsPath.GetBounds().Height; } set { } }
    //    public string Areastrg { get; set; } = null;
    //    public string Widthstrg { get; set; } = null;
    //    public string Heightstrg { get; set; } = null;
    //    public string PosXstrg { get; set; } = null;
    //    public string PosYstrg { get; set; } = null;
    //    public string Ariststrg { get; set; } = null;
    //    public string Anglestrg { get; set; } = null;
    //    public Dictionary<string, string> Properties { get; set; } = new Dictionary<string, string>();  
    //    #endregion


    //    #region Constructor
    //    internal InfoBox(List<PointD> points, int id) : base(points, id)
    //    {
    //        //this.ViewStates.VisibleBorder = true;
    //        //this.ViewStates.VisibleTextFigure = true;
    //        //this.Style.ColorPenLine = Color.Black;

    //        Properties.Add("Area", Anglestrg);
    //        Properties.Add("Width", Widthstrg);
    //        Properties.Add("Heigth", Heightstrg);
    //        Properties.Add("X", PosXstrg);
    //        Properties.Add("Y", PosYstrg);
    //        Properties.Add("Arists", Ariststrg);
    //        Properties.Add("Angle", Anglestrg);
    //    }
    //    #endregion

    //    #region Internla Method

    //    #endregion

    //    #region  Private Methods

    //    #endregion


    //}







        //internal class MatrixModel
    //{
    //    #region Fields
    //    private List<PointD> _pointsPolygon;
    //    #endregion

    //    #region Constructor
    //    internal MatrixModel(List<PointD> pointsPolygon)
    //    {
    //        this._pointsPolygon = pointsPolygon;    
    //    }
    //    #endregion

    //    #region Internal Methods

    //    #region Build Matrix Points
    //    internal double[,] BuildMatrixPoints()
    //    {
    //        double[,] figurePoints = new double[this._pointsPolygon.Count(), 2];

    //        foreach (var (point, indice) in this._pointsPolygon.Select((point, indice) => (point, indice)))
    //        {
    //            double x = point.X;
    //            double y = point.Y;

    //            figurePoints[indice, 0] = x;
    //            figurePoints[indice, 1] = y;
    //        }
    //        return figurePoints;  
    //    }
    //    #endregion

    //    #endregion

    //    #region Internla Static Methods

    //    #region Matrix Rotation
    //    internal static List<PointD> MatrixRotationPoints(PointD pointRef, double angle, List<PointD> points)
    //    {
    //        List<PointD> newPoints = new List<PointD>();

    //        double xref = pointRef.X;
    //        double yref = pointRef.Y;

    //        foreach (PointD  point in points)
    //        {
    //            double[] diferencia = new double[2]
    //            {
    //                point.X - xref,
    //                point.Y - yref
    //            };

    //            double[,] rotationPositive = MatrixModel.BuildMatrixPositive(angle);

    //            PointD newPoint = new PointD(rotationPositive[0, 0] * diferencia[0] + rotationPositive[0, 1] * diferencia[1],
    //                                       rotationPositive[1, 0] * diferencia[0] + rotationPositive[1, 1] * diferencia[1]);
    //            newPoint.X = newPoint.X + xref;
    //            newPoint.Y = newPoint.Y + yref;

    //            newPoint.X = Math.Round(newPoint.X);      //-- Cambios en los round
    //            newPoint.Y = Math.Round(newPoint.Y);

    //            newPoints.Add(newPoint);
    //        }

    //        return newPoints;

    //    }
    //    #endregion

    //    #region Matrix Scalation
    //    internal static List<PointF> MatrixScalation (PointF pointRef, List<PointF> points, float factortScale) 
    //    {
    //        List<PointF> pointsCtrl = new List<PointF>();

    //        foreach (PointF point in points)
    //        {
    //            float Xnw = pointRef.X + factortScale * (point.X - pointRef.X);
    //            float Ynw = pointRef.Y + factortScale * (point.Y - pointRef.Y);
    //            PointF pointNw = new PointF(Xnw, Ynw);
    //            pointsCtrl.Add(point);  
    //        }

    //        return pointsCtrl;
    //    }
    //    #endregion

    //    #region MatrixRotation
    //    internal static PointD MatrixRotationPoint(PointF pointRef, float angle, PointF poitn)
    //    {
    //        float xref = pointRef.X;    
    //        float yref = pointRef.Y;

    //        float[] diference = new float[2]
    //        {
    //            poitn.X - xref,
    //            poitn.Y - yref
    //        };

    //        double[,] rotationPositive = MatrixModel.BuildMatrixPositive(angle);

    //        PointD newPoint = new PointD(rotationPositive[0, 0] * diference[0] + rotationPositive[0, 1] * diference[1],
    //                                       rotationPositive[1, 0] * diference[0] + rotationPositive[1, 1] * diference[1]);
    //        newPoint.X = newPoint.X + xref;
    //        newPoint.Y = newPoint.Y + yref;

    //        return newPoint;

    //    }
    //    #endregion

    //    #region Matrix Transformation 
    //    internal static Matrix BuildMatrixTransformation()  //--- Se puedria precindir de este metodo ----
    //    {
    //        PointF[] intialPosition = new PointF[] { new PointF() };
    //        Matrix matrixTransformation = new Matrix();
    //        matrixTransformation.TransformPoints(intialPosition);
    //        return matrixTransformation;
    //    }
    //    #endregion

    //    #endregion

    //    #region Matrixs de Reflection (Complete)

    //    #endregion

    //    #region Private Methods

    //    #region Matrix Rotation Positive
    //    private static double[,] BuildMatrixPositive(double angle)  //--- Sentido anti Horario ---
    //    {
    //        double[,] rotationPositive = new double[,]
    //        {
    //            {Math.Cos(angle), (-1)*Math.Sin(angle)},
    //            {Math.Sin(angle), Math.Cos(angle) },
    //        };

    //        return rotationPositive;
    //    }
    //    #endregion

    //    #region Matrix Rotation Negative
    //    private static float[,] BuildMatrixNegative(float angle)  //--- Sentido Horario --- 
    //    {
    //        float[,] rotationNegative = new float[,]
    //        {
    //            {MathF.Cos(angle), MathF.Sin(angle) },
    //            {(-1)*MathF.Sin(angle), MathF.Cos(angle) }
    //        };
    //        return rotationNegative;
    //    }
    //    #endregion

    //    #endregion

    //}





        //internal static class Measures
    //{
    //    #region Internal Methods

    //    #region Calculate Area
    //    internal static double CalculateArea(double[,] matrixPoints)  //--- Lo ideal es que este metodo no reciba parametros ----
    //    {
    //        int rows = matrixPoints.GetLength(0) + 1;
    //        double[,] matrixReverse = new double[rows, matrixPoints.Rank];
    //        int count = 1;
    //        double result = 0;

    //        //--- Debe existir una forma mas facil de reasignar esos valores

    //        matrixReverse[0, 0] = matrixPoints[0, 0];
    //        matrixReverse[0, 1] = matrixPoints[0, 1];

    //        for (int i = matrixPoints.GetLength(0) - 1; i > 0; i--)
    //        {
    //            matrixReverse[count, 0] = matrixPoints[i, 0];
    //            matrixReverse[count, 1] = matrixPoints[i, 1];
    //            count++;
    //        }

    //        matrixReverse[count, 0] = matrixPoints[0, 0];
    //        matrixReverse[count, 1] = matrixPoints[0, 1];

    //        //---- Algoritmo para multiplicar los valores de la matriz de forma cruzada ---

    //        int nextn = 0;

    //        for (int i = 0; i < matrixReverse.GetLength(0) - 1; i++)
    //        {
    //            nextn = i + 1;
    //            double firtsValue = matrixReverse[i, 1] * matrixReverse[nextn, 0];
    //            double seccondValue = -1 * (matrixReverse[i, 0] * matrixReverse[nextn, 1]);
    //            result = result + (firtsValue + seccondValue);
    //        }

    //        result = result * (0.5f);

    //        //result = MathF.Round(result); //--- Modification---

    //        return result;
    //    }

    //    #endregion


    //    //--- Esta parte tendria que estar delegada a la clase Straight ----


    //    //--- This is be into a  Strigth ----

    //    #region DeterminePoints in Arist
    //    internal static Boolean DeterminePointArist(PointD startPoint, PointD endPoint, PointD pointRef, double tolerance)    //--- Este metodo tendria que etar dentro de polygon 
    //    {
    //        double distanceTotal = CalculatePointLineDistance(startPoint, endPoint);
    //        double distanceStart = CalculatePointLineDistance(startPoint, pointRef);
    //        double distanceEnd = CalculatePointLineDistance(endPoint, pointRef);

    //        if (distanceStart + distanceEnd <= distanceTotal + tolerance && distanceStart + distanceEnd >= distanceTotal - tolerance)
    //        {
    //            return true;
    //        }
    //        else
    //        {
    //            return false;
    //        }
    //    }
    //    #endregion

    //    //--- Exist Point in LenghtLine ---- 

    //    #endregion

    //    #region Private Methods 

    //    #region Calcular DistanciaLine 
    //    private static double CalculatePointLineDistance(PointD point1, PointD point2)   //--- Este metodo se puede delegar a una clase mas arriba ---
    //    {
    //        double distanciaX = point1.X - point2.X;
    //        double distanciaY = point1.Y - point2.Y;
    //        return Math.Sqrt( Math.Pow(distanciaX,2) + Math.Pow(distanciaY,2)); 
    //    }
    //    #endregion

    //    #endregion

    //}





        //internal class MenusStrips
    //{
    //    #region Properties
    //    public ContextMenuStrip MenuAristStrip { get; set; } = new ContextMenuStrip();
    //    #endregion


    //    #region Constructor
    //    public MenusStrips()
    //    {
    //        MenuAristStrip.Items.Add("Fixed", null, Fixed_onClick);
    //        MenuAristStrip.Items.Add("Move", null, Move_onClick);
    //    }
    //    #endregion


    //    #region Private Methods

    //    #region onClick Arist

    //    private void Fixed_onClick (object sender, EventArgs e)
    //    {

    //    }

    //    private void Move_onClick (object sender, EventArgs e)
    //    {

    //    }

    //    #endregion

    //    #endregion

    //}








        //internal static class MethodColl
    //{
    //    #region Fields
    //    private static Rectangle screenSize = Screen.PrimaryScreen.Bounds;

    //    #endregion

    //    #region Internal Methods

    //    #region SetVisibilityInital
    //    internal static void SetVisibleBorderInitial()
    //    {
    //        List<Area> areas = ElementsCollection.Areas;

    //        if (areas.Count > 0)
    //        {
    //            foreach (Polygon polygon in areas.SkipLast(1))
    //            {
    //                polygon.State.VisibleBorder = false;
    //            }
    //        }
    //        #region Code comented
    //        //List<Rackc> rackcs = elements.Racks;

    //        //if (rackcs.Count > 0)
    //        //{
    //        //    foreach (Rackc polygon in rackcs.SkipLast(1))
    //        //    {
    //        //        polygon.ViewStates.VisbleBorder = false;
    //        //    }
    //        //}

    //        //IQueryable<Polygonc> result = listPolygons.AsQueryable().SkipLast(1);
    //        //foreach (var polygon in result)
    //        //{
    //        //    polygon.ViewStates.VisbleBorder = false;
    //        //}
    //        #endregion
    //    }
    //    #endregion

    //    #region Determine Straight
    //    internal static PointF[] DetermineStraight(PointF startPoint, PointF endPoint, double setOffset = 0f)  
    //    {
    //        PointF[] result = new PointF[2];
    //        float angle = MathF.Atan2(endPoint.Y - startPoint.Y, endPoint.X - startPoint.X);

    //        double DeltaX = setOffset * Math.Sin(angle);
    //        double DeltaY = setOffset * Math.Cos(angle);

    //        PointF startArits = new PointF(startPoint.X + (float)DeltaX, startPoint.Y - (float)DeltaY);
    //        PointF endArist = new PointF(endPoint.X + (float)DeltaX, endPoint.Y - (float)DeltaY);

    //        result[0] = startArits;
    //        result[1] = endArist;

    //        return result;

    //    }
    //    #endregion

    //    #region Determine Oring Points
    //    internal static List<PointF> DetermineOringPoints(int numberVertex, List<PointF> pointsBorder) 
    //    {
    //        List<PointF> pointsOring = new List<PointF>();

    //        switch (numberVertex)
    //        {
    //            case 0:
    //                pointsOring.Add(pointsBorder.ElementAt(4));
    //                break;
    //            case 1:
    //                pointsOring.Add(pointsBorder.ElementAt(6));
    //                pointsOring.Add(pointsBorder.ElementAt(4));
    //                break;
    //            case 2:
    //                pointsOring.Add(pointsBorder.ElementAt(6));
    //                break;
    //            case 3:
    //                pointsOring.Add(pointsBorder.ElementAt(6));
    //                pointsOring.Add(pointsBorder.ElementAt(0));
    //                break;
    //            case 4:
    //                pointsOring.Add(pointsBorder.ElementAt(0));
    //                break;
    //            case 5:
    //                pointsOring.Add(pointsBorder.ElementAt(0));
    //                pointsOring.Add(pointsBorder.ElementAt(2));
    //                break;
    //            case 6:
    //                pointsOring.Add(pointsBorder.ElementAt(2));
    //                break;
    //            case 7:
    //                pointsOring.Add(pointsBorder.ElementAt(2));
    //                pointsOring.Add(pointsBorder.ElementAt(4));
    //                break;  
    //        }
    //        return pointsOring;
    //    }
    //    #endregion

    //    #region Determine line Mobile
    //    internal static List<PointF> DetemineLinesMobible(int numberVertex, List<PointF> pointsBorder)
    //    {
    //        List<PointF> linesMobible = new List<PointF>();
    //        switch (numberVertex)
    //        {
    //            case 0:
    //                linesMobible.Add(pointsBorder.ElementAt(0));    
    //                break;
    //            case 1:
    //                linesMobible.Add(pointsBorder.ElementAt(0));
    //                linesMobible.Add(pointsBorder.ElementAt(2));    
    //                break;
    //            case 2:
    //                linesMobible.Add(pointsBorder.ElementAt(2));
    //                break;
    //            case 3:
    //                linesMobible.Add(pointsBorder.ElementAt(2));
    //                linesMobible.Add(pointsBorder.ElementAt(4));
    //                break;
    //            case 4:
    //                linesMobible.Add(pointsBorder.ElementAt(4));
    //                break;
    //            case 5:
    //                linesMobible.Add(pointsBorder.ElementAt(4)); 
    //                linesMobible.Add(pointsBorder.ElementAt(6));
    //                break;
    //            case 6:
    //                linesMobible.Add(pointsBorder.ElementAt(6));    
    //                break;
    //            case 7:
    //                linesMobible.Add(pointsBorder.ElementAt(6));    
    //                linesMobible.Add(pointsBorder.ElementAt(0));
    //                break;
    //        }

    //        return linesMobible;
    //    }
    //    #endregion

    //    #region Get Id StaticVertex
    //    internal static List<int> GetIdVertex(List<PointD> pointsFigure, List<PointD> contPoints)
    //    {
            
    //        if(contPoints.Count() == 1)
    //        {
    //            PointD pointRef = contPoints.ElementAt(0);
    //            return GetId(pointRef, pointRef, pointsFigure); 
    //        }

    //        else if (contPoints.Count() > 1)
    //        {
    //            PointD startPoint = contPoints[0];
    //            PointD endPoint = contPoints[1];
    //            return GetId(startPoint, endPoint, pointsFigure);      
    //        }
    //        else
    //        {
    //            return new List<int>();
    //        }
        
    //    }
    //    #endregion

    //    #endregion

    //    #region Private Methods

    //    #region Get Id Vertex Figure
    //    private static List<int> GetId(PointD startPoint, PointD endPoint, List<PointD> points)   //--- no se esta implementando  ----
    //    {
    //        List<int> listId = new List<int>();

    //        foreach (var (point, index) in points.Select((point, index) => (point, index)))
    //        {
    //            Boolean exsitPoint = Measures.DeterminePointArist(startPoint, endPoint, point, 1);

    //            if (exsitPoint)
    //            {
    //                listId.Add(index);
    //            }
    //        }

    //        return listId;  
    //    }

    //    #endregion

    //    #endregion

    //}







        //internal class PolygonFigures
    //{
    //    #region Fields

    //    private int _id = 0;

    //    private List<PointD> pointsRectangle = new List<PointD>
    //    {
    //        new PointD(300, 300),
    //        new PointD(650, 300),
    //        new PointD(650, 500),
    //        new PointD(300, 500)
    //    };

    //    private List<PointD> pointTriangle = new List<PointD>
    //    {
    //        new PointD(300, 300),
    //        new PointD(500, 700),
    //        new PointD(100, 700)

    //    };

    //    private List<PointD> pointsFigure1 = new List<PointD> 
    //    {
    //        new PointD(50, 50),   
    //        new PointD(850, 50),
    //        new PointD(850, 450), 
    //        new PointD(1250, 450),
    //        new PointD(1250, 850),
    //        new PointD(50, 850)
    //    };

    //    private List<PointD> pointsFigure2 = new List<PointD>
    //    {
    //        new PointD(50, 250),
    //        new PointD(400, 200),
    //        new PointD(400, 250),
    //        new PointD(350, 300),
    //        new PointD(200, 300)  
    //    };
       
    //    private List<PointD> pointsRackT1 = new List<PointD>
    //    {
    //        new PointD(80, 100),
    //        new PointD(180, 100),
    //        new PointD(180, 160),
    //        new PointD(80, 160)
    //    };

    //    #endregion

    //    #region Properties
    //    public FigureC RectangleFig { get; }
    //    public FigureC Figure1 { get; } 
    //    public FigureC Figure2 { get; }
    //    public FigureC TriangleFig { get; }
    //    public FigureC RackFig { get; }
    //    #endregion

    //    #region Constructor
    //    public PolygonFigures()
    //    {
    //        RectangleFig = new FigureC(this.pointsRectangle, 0);
    //        Figure1 = new FigureC(pointsFigure1, 1);
    //        Figure2 = new FigureC(pointsFigure2, 2);
    //        TriangleFig = new FigureC(pointTriangle, 3);
    //        RackFig = new FigureC(pointsRackT1, 4);
    //    }
    //    #endregion


    //}







        //internal class Rackc : Polygon
    //{
    //    #region Properties
    //    public double Heigth { get; set; }  
    //    public double Width { get; set; }
    //    public double Depth { get; set; }   
    //    public int Crossbars { get; set; }  
    //    public int Id { get; set; } 
        
    //    #endregion

    //    #region Constructor
    //    public Rackc(List<PointD> pointsRack, int id) : base(pointsRack, id)
    //    {
    //        this.Id = id;
    //    }
    //    #endregion

    //    #region Public Methods
    //    //--- Metodo que solo contemplara el vertice del border ---
    //    #endregion

    //    #region Private Methods

    //    #endregion


    //    #region Internal Class
    //    #endregion

    //    #region Notes Help
    //    #endregion
    //}







        //internal class Scales
    //{

    //    #region Determine Direction Scale
    //    //internal static void ScaleDirection(PointF prevLocation, MouseEventArgs e)
    //    //{
    //    //    float deltaY = e.Y - prevLocation.Y;
    //    //    float deltaX = e.X - prevLocation.X;
    //    //    //int IdvertBorder = state.vertexBorder.Id;

    //    //    if (IdvertBorder == 3 || IdvertBorder == 7)
    //    //    {
    //    //        if (Math.Abs(deltaX) > 0)
    //    //        {
    //    //            #region Code comented

    //    //            //--- Esto se debe determinar por una funcion matematica para que siempre se tenga el mismo comportamiento ----

    //    //            state.prevLoctonVertexBorder = e.Location;
    //    //            List<PointF> newPoints = new List<PointF>();

    //    //            foreach (var (point, index) in state.areac.Points.Select((point, index) => (point, index)))
    //    //            {
    //    //                state.scaleFactor = 1f + (deltaX/600.0f);
    //    //                List<int> staticPoints = state.StaticPoints;
    //    //                List<int> constPoints = state.constMobilbePoints;

    //    //                if (staticPoints.Contains(index))
    //    //                {
    //    //                    newPoints.Add(point);
    //    //                }
    //    //                else if (!constPoints.Contains(index))
    //    //                {
    //    //                    newPoints.Add(new PointF(point.X * state.scaleFactor, point.Y));
    //    //                }
    //    //                else //(constPoints.Contains(index))
    //    //                {
    //    //                    newPoints.Add(new PointF(point.X + deltaX, point.Y));
    //    //                }
    //    //            }

    //    //            state.areac.Points = newPoints;
    //    //            state.pictureBox.Refresh();

    //    //            #endregion
    //    //        }
    //    //    }

    //    //    if (IdvertBorder == 1 || IdvertBorder == 5)
    //    //    {
    //    //        if (Math.Abs(deltaY) > 0)
    //    //        {
                    
    //    //        }
    //    //    }

    //    //    if (IdvertBorder == 0 || IdvertBorder == 2 || IdvertBorder == 4 || IdvertBorder == 6)
    //    //    {
    //    //        //state.prevLoctonVertexBorder = e.Location;

                
    //    //    }
    //    //}
    //    #endregion

    //    #region ScaleFigure
    //    //internal static void ScaleFigure(States state, MouseEventArgs e)
    //    //{
    //    //    //float deltaY = e.Y - state.prevLoctonVertexBorder.Y;
    //    //    //float deltaX = e.X - state.prevLoctonVertexBorder.X;

    //    //    //state.prevLoctonVertexBorder = e.Location;
    //    //    List<PointF> newPoints = new List<PointF>();

    //    //    foreach (var (point, index) in state.areac.Points.Select((point, index) => (point, index)))
    //    //    {
    //    //        //state.scaleFactor = 1f + deltaX / 1000.0f;
    //    //        //List<int> idPoints = state.StaticPoints;

    //    //        //if (idPoints.Contains(index))
    //    //        //{
    //    //        //    newPoints.Add(point);
    //    //        //}
    //    //        //else
    //    //        //{
    //    //        //    newPoints.Add(new PointF(point.X * state.scaleFactor, point.Y));
    //    //        //}
    //    //    }

    //    //    state.areac.Points = newPoints;
    //    //    state.pictureBox.Refresh();
    //    //}
    //    #endregion
    //}

















    //internal class States
    //{

    //    public int GlobalPolygons { get; set; } = 0;
    //    public int NumAreas { get; set; } = 0;
    //    public int NumRacks { get; set; } = 0;

    //    public Boolean isDrawing { get; set; } = false;
    //    public Boolean isDraggingFigure { get; set; } = false;   
    //    public Boolean isDraggingVertex { get; set; } = false;
    //    public Boolean isDraggingVertexBorder { get; set; } = false;    
    //    public Boolean isDraggingPlane { get; set; } = false;
    //    public Boolean isAdddingVertex { get; set; } = false;
    //    public Boolean isErasingVertex { get; set; } = false;
    //    public Boolean isDraggingArist { get; set; } = false;
    //    public Boolean isDragginAristSubA { get; set; } = false;   


    //    public IObjectElement ElementCurrent { get; set; }     

    //    public ControlProperties controlsProperties { get; set; }   
    //    public Area AreaCurrent { get; set; }    
    //    public Rackc RackCurrent { get; set; }       
    //    public Vertex VertexCurrent { get; set; }  
    //    public LengthLine LengthLineCurrent { get; set; } 
    //    public PictureBox pictureBox { get; set; }
    //    public ContextMenuStrip menuStripPictureBox { get; set; }
    //    public Polygon PolygonCurrent { get; set; }    


    //    public PointD OffsetArea { get; set; }
    //    public PointD PreviousLocation { get; set; }
    //    public PointD PreviousLoctinVertx { get; set; } 
    //    public PointD PreviousLocationArist { get; set; }
    //    public List<Area> AreasList { get; set; }       
    //    public List<Polygon> Polygons { get; set; }
    //    public List<ObjectElement> Elements { get; set; }    //--- Esta sera la nueva lista de todos los elementos que se dibujen sobre el panel ---

    //}



        //internal class Polygon : ObjectElement
    //{
    //    #region Fields
    //    private PolygonState _statePolygon;
    //    private PolygonStyle _stylePolygon;
    //    private GraphicsPath _graphicsPath;
    //    private RectangleF _rectangleF;
    //    #endregion

    //    #region Properties
    //    public double Area { set; get; }
    //    public double AngleRotation { get; set; } = 0f;
    //    public int NumberArist { get; set; }    
    //    public double WidhReglBorder { get; set; }
    //    internal double HieghtRglBorder { get; set; }
    //    public GraphicsPath GraphcsPath { get { return this._graphicsPath; } set { } }
    //    public List<PointD> Points { get; set; } = new List<PointD>();
    //    public List<PointD> PntsRectglBordr { get; set; } = new List<PointD>();
    //    public List<PointD> PntsVertxBordr { get; set; } = new List<PointD>(); 
    //    public PointD CenterRectangleBorder { get; set; }
    //    public PointD[] LineRotaion { get; set; } = new PointD[2];  //--- Vale temp ---
    //    public ContextMenuStrip ContxtMenuStrpPolygon { get; set; } = new ContextMenuStrip();
    //    public List<Vertex> VertexBorder { get; set; } = new List<Vertex>();    
    //    public List<Vertex> VertexFigure { get; set; }
    //    public List<Vertex> VertexLight { get; set; } = new List<Vertex>();
    //    public List<LengthLine> LengthLinesMeasures { get; set; } = new List<LengthLine>();
    //    public List<LengthLine> LengthLinesFigure { get; set; } = new List<LengthLine>();
    //    public virtual PolygonState State { get { return _statePolygon; } }
    //    public virtual PolygonStyle Style { get { return _stylePolygon; } }    
    //    #endregion

    //    #region Constructor
    //    public Polygon(List<PointD> points, int id)
    //    {
    //        this.Points = points;
    //        this.Name = $"Polygon{id}";
    //        this.Id = id;
    //        this._statePolygon = new PolygonState();
    //        this._stylePolygon = new PolygonStyle();    
    //        this._graphicsPath = new GraphicsPath();
    //        this._graphicsPath.AddPolygon(DoubletoFloats(points));
    //        this._rectangleF = this._graphicsPath.GetBounds();
    //        this.WidhReglBorder = this._graphicsPath.GetBounds().Width;
    //        this.HieghtRglBorder = this._graphicsPath.GetBounds().Height;
    //        this.VertexFigure = CreateVertexFigure(this.Points);
    //        this.CreateVertexBoder(this._rectangleF);
    //        this.VertexLight = CreateVertexLighB(this.Points);
    //        this.LengthLinesMeasures = this.CreateLinesMesure(points);
    //        this.Area = CaclulateArea();

    //        #region CheckMenuStrp (Working, Inactive)
    //        ContxtMenuStrpPolygon.Items.Add("Borrar");
    //        ContxtMenuStrpPolygon.Items.Add("Cortar");
    //        ContxtMenuStrpPolygon.Items.Add("Copiar");
    //        ContxtMenuStrpPolygon.Items.Add("Duplicar");
    //        ContxtMenuStrpPolygon.Items.Add("Bloquear/Desbloquear");
    //        #endregion 
    //    }
    //    #endregion


    //    #region Internal Methods

    //    #region Buuld Polygon

    //    internal void UpdatePolygon()
    //    {
    //        List<PointD> points = this.Points;
    //        this._graphicsPath = new GraphicsPath();
    //        this._graphicsPath.AddPolygon(DoubletoFloats(points));
    //        RectangleF rectangleRef = this._graphicsPath.GetBounds();
    //        this.WidhReglBorder = this._graphicsPath.GetBounds().Width;
    //        this.HieghtRglBorder = this._graphicsPath.GetBounds().Height;
    //        //this.VertexFigure = this.CreateVertexFigure(points);     //--- Reviw operations ----- 
    //        this.VertexFigure = this.UpdateVertexFigure(points);     //--- Modification   //this.CreateVertexFigure(points);         //--- Change to Method Update

    //        this.CreateVertexBoder(rectangleRef);                        //--- Change to Method Update
    //        this.VertexLight = this.CreateVertexLighB(points);           //--- Change to Method Update


    //        this.UpdateAristes();
    //        this.Area = this.CaclulateArea();
    //    }

    //    #region Prototype

    //    #endregion

    //    internal void Rebuild()
    //    {
    //        List<PointD> points = this.Points;
    //        this._graphicsPath = new GraphicsPath();
    //        this._graphicsPath.AddPolygon(DoubletoFloats(points)); 
    //        RectangleF rectangleRef = this._graphicsPath.GetBounds();
    //        this.VertexFigure = CreateVertexFigure(this.Points);
    //        this.CreateVertexBoder(rectangleRef);
    //        this.VertexLight = this.CreateVertexLighB(points);
    //        this.LengthLinesMeasures =  this.CreateLinesMesure(points);
    //        this.Area = this.CaclulateArea();
    //    }
    //    #endregion

    //    #region Select Vertex Figure

    //    internal Vertex SelecVertexFigure (PointF location)  
    //    {
    //        foreach (Vertex vertex in this.VertexFigure)
    //        {
    //            RectangleF rectangleVrtx = vertex.RectangleBorder;
    //            if (rectangleVrtx.Contains(location))
    //                return vertex;
    //        }
    //        return new Vertex(new PointD(), -1);
    //    }

    //    #endregion

    //    #region Selelct Vertex Border
    //    internal Vertex SelectVertexBorder(PointF location)
    //    {
    //        List<Vertex> vertexBorder = this.VertexBorder;

    //        foreach (Vertex vertex in vertexBorder)
    //        {
    //            RectangleF rectangleVrtx = vertex.RectangleBorder;
    //            if (rectangleVrtx.Contains(location))
    //            {
    //                return vertex;
    //            }
    //        }
    //        return new Vertex(new PointD(), -1);
    //    }

    //    #endregion

    //    #region Selected Arist Border 
    //    internal LengthLine SelectLengthLineBorder (PointD location)
    //    {
    //        List<LengthLine> lengthLines = this.LengthLinesMeasures;
    //        foreach (LengthLine lengthLine in lengthLines)
    //        {
    //            Boolean selected = false;
    //            selected = lengthLine.DeterminExistPoint(location, 2);
    //            if (selected)
    //            {
    //                return lengthLine;  
    //            }
    //        }

    //        return new LengthLine(-1, new PointD(), new PointD());
    //    }
    //    #endregion

    //    #region Delete Aris
    //    internal void DeleteArist()   //--- Inactive ----
    //    {

    //    }
    //    #endregion

    //    #region Add Arist
    //    internal void AddArist()  // --- Inactive ----
    //    {

    //    }
    //    #endregion

    //    #region Rotate Polygon (Inactive)
    //    internal void RotatePolygon(float angle)
    //    {
    //        List<PointD> points = this.Points;
    //        PointD pointRef = this.CenterRectangleBorder;
    //        List<PointD> newPoints = MatrixModel.MatrixRotationPoints(pointRef, angle, points);
    //        this.Points = newPoints;
    //        this.AngleRotation = angle;

    //    }
    //    #endregion

    //    #region Clone Prototype
    //    internal Polygon Clone()   //---- Review Implementation ---
    //    {
    //        return this;
    //    }
    //    #endregion

    //    #endregion

    //    #region Private Methods

    //    #region Update Vertex Figure (Inactive)

    //    private List<Vertex> UpdateVertexFigure( List<PointD> points)  //---- Este metodo es el que se debe implementar ----
    //    {
    //        List<Vertex> result = new List<Vertex>();
    //        for (int i = 0; i < points.Count; i++)
    //        {
    //            this.VertexFigure[i].PointVertex = points[i];
    //            this.VertexFigure[i].UpdateVertex();
                
    //        }

    //        return this.VertexFigure;
    //    }
    //    #endregion

    //    #region Create Vertex Figure
    //    private List<Vertex> CreateVertexFigure(List<PointD> points)   //---- Idealemnte que retorne los valores para saber que estamos calculando ---
    //    {
    //        List<Vertex> vertexFigure = new List<Vertex>();
    //        int index = 0;
    //        Vertex vertexControl;

    //        foreach (PointD point in points)
    //        {
    //            vertexControl = new Vertex(point, index);
    //            vertexFigure.Add(vertexControl);
    //            index++;
    //        }
    //        return vertexFigure;
    //    }
    //    #endregion

    //    #region Create Vertex Border
    //    private void CreateVertexBoder(RectangleF rectangleBorder)
    //    {
    //        List<Vertex> vertexBorder = new List<Vertex>();
    //        List<PointD> pointsBorder = new List<PointD>();
    //        List<PointD> pointsVertxBorder = new List<PointD>();
    //        PointD centerBorder = new PointD(rectangleBorder.X + rectangleBorder.Width / 2, rectangleBorder.Y + rectangleBorder.Height / 2);
    //        int index = 0;

    //        pointsBorder.Add(new PointD(rectangleBorder.Left, rectangleBorder.Top));
    //        pointsBorder.Add(new PointD(rectangleBorder.Left + rectangleBorder.Width / 2, rectangleBorder.Top));
    //        pointsBorder.Add(new PointD(rectangleBorder.Right, rectangleBorder.Top));
    //        pointsBorder.Add(new PointD(rectangleBorder.Right, rectangleBorder.Top + rectangleBorder.Height / 2));
    //        pointsBorder.Add(new PointD(rectangleBorder.Right, rectangleBorder.Bottom));
    //        pointsBorder.Add(new PointD(rectangleBorder.Left + rectangleBorder.Width / 2, rectangleBorder.Bottom));
    //        pointsBorder.Add(new PointD(rectangleBorder.Left, rectangleBorder.Bottom));
    //        pointsBorder.Add(new PointD(rectangleBorder.Left, rectangleBorder.Top + rectangleBorder.Height / 2));
    //        pointsBorder.Add(new PointD(centerBorder.X, rectangleBorder.Y - 60));

    //        pointsVertxBorder.Add(new PointD(rectangleBorder.Left, rectangleBorder.Top));
    //        pointsVertxBorder.Add(new PointD(rectangleBorder.Right, rectangleBorder.Top));
    //        pointsVertxBorder.Add(new PointD(rectangleBorder.Right, rectangleBorder.Bottom));
    //        pointsVertxBorder.Add(new PointD(rectangleBorder.Left, rectangleBorder.Bottom));

    //        foreach (PointD point in pointsBorder)
    //        {
    //            vertexBorder.Add(new Vertex(point, index));
    //            index++;
    //        }

    //        PointD starline = new PointD(centerBorder.X, centerBorder.Y);
    //        PointD endLine = new PointD(pointsBorder.Last().X, pointsBorder.Last().Y);

    //        this.PntsRectglBordr = pointsBorder;
    //        this.PntsVertxBordr = pointsVertxBorder;
    //        this.CenterRectangleBorder = centerBorder;
    //        this.VertexBorder = vertexBorder;    
    //        this.LineRotaion = new PointD[] { starline, endLine };
    //    }
    //    #endregion

    //    #region Create LightBorder (Unworking)
    //    private List <Vertex> CreateVertexLighB(List<PointD> points)
    //    {
    //        int next = 0;
    //        int index = 0;
    //        Font font = new Font("Arial", 8, FontStyle.Regular);
    //        List<Vertex> vertexLights = new List<Vertex>();

    //        for (int i = 0; i < points.Count(); i++)
    //        {
    //            PointD startPoint = points[i];

    //            if (i == points.Count() - 1)
    //            {
    //                next = 0;
    //            }
    //            else
    //            {
    //                next = i + 1;
    //            }
    //            PointD endPoint = points[next];

    //            Straight linepolygn = new Straight(index, startPoint, endPoint);
    //            PointD pointMedium = linepolygn.PointCenter;

    //            float offsetX = 10 / 2;
    //            float offsetY = font.Height / 2;

    //            PointD pointfts = new PointD(startPoint.X - offsetX, startPoint.Y - offsetY);
    //            PointD pointScd = new PointD(endPoint.X - offsetX, endPoint.Y - offsetY);

    //            vertexLights.Add(new Vertex(pointfts, index));
    //            vertexLights.Add(new Vertex(pointScd, index++));
    //            index++;
    //        }

    //        return vertexLights;    

    //    }
    //    #endregion

    //    #region DoubletoFloat 
    //    private PointF[] DoubletoFloats(List<PointD> points)
    //    {
    //        List<PointF> pointsF = new List<PointF>();

    //        for (int i = 0; i < points.Count; i++)
    //        {
    //            float value1 = (float)points[i].X;
    //            float value2 = (float)points[i].Y;
    //            pointsF.Add(new PointF(value1, value2));
    //        }

    //        return pointsF.ToArray();
    //    }
    //    #endregion

    //    #region Create Arists (Inactive)
    //    private void CreateArist(List<PointF> points)  
    //    {
    //        int numLengthLine = 0;
    //        int next = 0;
    //        int numPoints = points.Count;

    //        List<LengthLine> lengthLineMessures = new List<LengthLine>();
    //        List<LengthLine> lenghtLineFigures = new List<LengthLine>();

    //        for (int i = 0; i < numPoints; i++)
    //        {
    //            PointD startPoint = Points[i];

    //            if (i == Points.Count - 1)
    //            {
    //                next = 0;
    //            }
    //            else
    //            {
    //                next = i + 1;
    //            }
    //            PointD endPoint = Points[next];

    //            LengthLine LengthMess = new LengthLine(numLengthLine, startPoint, endPoint, 30);
    //            LengthLine LengthFig = new LengthLine(numLengthLine, startPoint, endPoint);

    //            LengthMess.State.VisibleLength = true;
    //            LengthMess.State.VisibleName = false;       
    //            lenghtLineFigures.Add(LengthFig);       
    //            lengthLineMessures.Add(LengthMess);     
    //            numLengthLine++;

    //            //---- review this part, because it will be out ---

    //            this.LengthLinesMeasures =lengthLineMessures;
    //            this.LengthLinesFigure = lenghtLineFigures;   
              
    //        }
    //    }


    //    #region Create Lines Mesure
    //    private List<LengthLine> CreateLinesMesure(List<PointD> points)
    //    {
    //        int lineId = 0;
    //        int next = 0;
    //        int numPoints = points.Count;
    //        List<LengthLine> linesMesure = new List<LengthLine>();

    //        for (int i = 0; i < numPoints; i++)
    //        {
    //            PointD startPoint = Points[i];

    //            if (i == Points.Count - 1)
    //            {
    //                next = 0;
    //            }
    //            else
    //            {
    //                next = i + 1;
    //            }
    //            PointD endPoint = Points[next];

    //            LengthLine LengthMess = new LengthLine(lineId, startPoint, endPoint, 30);
    //            LengthMess.State.VisibleLength = true;
    //            LengthMess.State.VisibleName = false;
    //            linesMesure.Add(LengthMess);
    //            lineId++;
    //        }

    //        return linesMesure;
    //    }
    //    #endregion

    //    #region Create Lines Arists (Inactive)
    //    private List<LengthLine> CreateArists(List<PointF> points)
    //    {
    //        int lineId = 0;
    //        int next = 0;
    //        int numPoints = points.Count;
    //        List<LengthLine> linesFigure = new List<LengthLine>();

    //        for (int i = 0; i < numPoints; i++)
    //        {
    //            PointD startPoint = Points[i];

    //            if (i == Points.Count - 1)
    //            {
    //                next = 0;
    //            }
    //            else
    //            {
    //                next = i + 1;
    //            }
    //            PointD endPoint = Points[next];

    //            LengthLine LengthFig = new LengthLine(lineId, startPoint, endPoint);
    //            LengthFig.State.VisibleLength = false;
    //            LengthFig.State.VisibleName = false;
    //            linesFigure.Add(LengthFig);
    //            lineId++;
    //        }
    //        return linesFigure;
    //    }
    //    #endregion

    //    private void UpdateAristes()
    //    {
    //        int next = 0;
    //        int numPoints = Points.Count;
    //        List<LengthLine> LengthMess = this.LengthLinesMeasures;     
    //        //List<LengthLine> LenghtFig = this.LengthLinesFigure;  ---- Se tendria que delegar a otro metodo 

    //        for (int i = 0; i < numPoints; i++)
    //        {
    //            PointD startPoint = Points[i];

    //            if (i == Points.Count - 1)
    //            {
    //                next = 0;
    //            }
    //            else
    //            {
    //                next = i + 1;
    //            }
    //            PointD endPoint = Points[next];

    //            //LenghtFig[i].StartPoint = startPoint;
    //            //LenghtFig[i].EndPoint = endPoint;
    //            //LenghtFig[i].UpdateLengthLine();                                

    //            LengthMess[i].StartPoint = startPoint;                   
    //            LengthMess[i].EndPoint = endPoint;
    //            LengthMess[i].UpdateLengthLine();                        

    //        }
    //    }
    //    #endregion

    //    #region Calculate Area
    //    private double CaclulateArea()
    //    {
    //        double area = 0;
    //        MatrixModel polygonMatrix = new MatrixModel(this.Points);
    //        double[,] matrixPoints = polygonMatrix.BuildMatrixPoints();
    //        area = Measures.CalculateArea(matrixPoints);
    //        area = Math.Round(area);

    //        return area;
    //    }
    //    #endregion

    //    #region Build RectangleBorder  (to rotate the Point rotation) 

    //    private List<PointF> BuildRectangle(List<PointF> points)
    //    {
    //        List<PointF> pointsFundamental = new List<PointF>();

    //        var pointsX = points.OrderBy(p => p.X);
    //        var pointsY = points.OrderBy(p => p.Y);

    //        PointF point1 = new PointF(pointsX.First().X, pointsY.First().Y);
    //        PointF point2 = new PointF(pointsX.Last().X, pointsY.First().Y);
    //        PointF point3 = new PointF(pointsX.First().X, pointsY.Last().Y);
    //        PointF point4 = new PointF(pointsX.Last().X, pointsY.Last().Y);

    //        pointsFundamental.Add(point1);
    //        pointsFundamental.Add(point2);
    //        pointsFundamental.Add(point3);
    //        pointsFundamental.Add(point4);

    //        return pointsFundamental;
    //    }
    //    #endregion

    //    #endregion

    //    #region Scale Polygon 
    //    internal void ScalePolygon(PointF diferenceMotion, PointF location)
    //    {

    //        float factorX = diferenceMotion.X;
    //        float factorY = diferenceMotion.Y;

    //        List<PointD> newPoints = new List<PointD>();

    //        foreach (PointD point in this.Points)
    //        {
    //            PointD controlPoint = new PointD(point.X * factorX, point.Y * factorY);
    //            newPoints.Add(controlPoint);
    //        }
    //    }
    //    #endregion

    //    #region Rotate Figure (Inactive)
    //    //internal void RotatePolygon(PointF locationMouse)   //--- Test function ----
    //    //{
    //    //    float angle = MathF.Atan2(locationMouse.Y - this.centerBorder.Y, locationMouse.X - this.centerBorder.X);
    //    //    List<PointF> newPoints = new List<PointF>();
    //    //    newPoints = MatrixModel.MatrixRotation(this.centerBorder, angle, this.Points);
    //    //    this.Points = newPoints;
    //    //}
    //    #endregion
    //}









    //internal class Straight : ObjectElement
    //{
    //    #region Fields
    //    private PointD _startPoint = new PointD();
    //    private PointD _endPoint = new PointD();
    //    private StraightStyle _straightStyle;
    //    private StraightState _straightState;
    //    #endregion

    //    #region Properties

    //    #region Properties Fundamental
    //    public virtual StraightStyle Style { get { return this._straightStyle; } }
    //    public virtual StraightState State { get { return this._straightState; } }
    //    #endregion

    //    public double Lenght { get; set; }
    //    public PointD StartPoint { get { return this._startPoint; } set { this._startPoint = value; } }
    //    public PointD EndPoint { get { return this._endPoint; } set { this._endPoint = value; } }
    //    public double Slope { get; set; }
    //    public ContextMenuStrip ContextMenuStrip { get; set; } = new ContextMenuStrip();
    //    #endregion

    //    #region Constructor
    //    internal Straight(int id, PointD startPoint, PointD endPoint)
    //    {
    //        this.Id = id;
    //        this.Name = $"Straight{id}";
    //        this.StartPoint = startPoint;
    //        this.EndPoint = endPoint;
    //        this.Location = startPoint;
    //        this._straightStyle = new StraightStyle();
    //        this._straightState = new StraightState();
    //        this.Lenght = GetLength(startPoint, endPoint);
    //        this.PointCenter = GetPointMedium(startPoint, endPoint);
    //        this.Slope = CalculateSlop(startPoint, endPoint);
    //    }
    //    #endregion

    //    #region Methods

    //    #region Fundamental Methods
    //    public void UpdateStraight()
    //    {
    //        PointD startPoint = this.StartPoint;
    //        PointD endPoint = this.EndPoint;
    //        this.Location = startPoint;
    //        this.Lenght = GetLength(startPoint, endPoint);
    //        this.PointCenter = GetPointMedium(startPoint, endPoint);
    //        this.Slope = CalculateSlop(startPoint, endPoint);
    //    }
    //    #endregion

    //    #region Internal Methods

    //    #region Determine Exists Point
    //    internal Boolean DeterminExistPoint(PointD point, float tolerance)
    //    {
    //        PointD startPoint = this.StartPoint;
    //        PointD endPoint = this.EndPoint;
    //        double distanceTotal = GetLength(startPoint, endPoint);
    //        double distanceStart = GetLength(startPoint, point);
    //        double distanceEnd = GetLength(endPoint, point);

    //        if (distanceStart + distanceEnd <= distanceTotal + tolerance && distanceStart + distanceEnd >= distanceTotal - tolerance)
    //        {
    //            return true;
    //        }
    //        else
    //        {
    //            return false;
    //        }
    //    }
    //    #endregion

    //    #region Determine Ecuation (Inactive)
    //    internal float Ecuation(PointF start, PointF end, PointF location)
    //    {
    //        PointF newPoint = new PointF();
    //        float X = location.X;
    //        float Y = 0;

    //        if ((end.X - start.X) == 0)
    //        {
    //            newPoint = new PointF(location.X, start.Y);
    //        }
    //        else
    //        {
    //            Y = ((end.Y - start.Y) / (end.X - start.X) * (X - start.X)) + start.Y;
    //            newPoint = new PointF(start.X, Y);
    //        }

    //        return Y;
    //    }

    //    #endregion 

    //    #endregion

    //    #region Private Methods
    //    #region Get Distance Line
    //    private double GetLength(PointD point1, PointD point2)
    //    {
    //        double distanciaX = point1.X - point2.X;
    //        double distanciaY = point1.Y - point2.Y;
    //        return Math.Sqrt(Math.Pow(distanciaX, 2) + Math.Pow(distanciaY, 2));

    //    }
    //    #endregion

    //    #region Get Point Medium
    //    private PointD GetPointMedium(PointD startPoint, PointD endPoint)
    //    {
    //        PointD pointMedium = new PointD();
    //        double pX = (startPoint.X + endPoint.X) / 2;
    //        double pY = (startPoint.Y + endPoint.Y) / 2;
    //        return pointMedium = new PointD(pX, pY);
    //    }
    //    #endregion

    //    #region Calculate Slope
    //    private double CalculateSlop(PointD start, PointD end)
    //    {
    //        double slope = 0;
    //        if (end.Y - start.Y == 0)
    //            slope = 0;
    //        if (end.X - start.X == 0)
    //            slope = float.NaN;
    //        else
    //            slope = (end.Y - start.Y) / (end.X - start.X);

    //        return slope;
    //    }
    //    #endregion

    //    #endregion

    //    #endregion
    //}











    //internal class Area : Polygon
    //{
    //    #region Fields
    //    private int subcount = 0;
    //    private AreaState _stateArea = new AreaState();
    //    private AreaStyle _styleArea = new AreaStyle();
    //    #endregion

    //    #region Properties
    //    public Boolean LockProperties { get; set; } = false;
    //    public List<Rackc> Racks { get; set; }
    //    public List<SubAreac> SubAreasc { get; set; } = new List<SubAreac>();
    //    public List<LengthLine> LinesAreas { get; set; } = new List<LengthLine>();
    //    public List<LengthLine> LinesDefaultToDefine { get; set; } = new List<LengthLine>();    //--- New  implementation ----- 
    //    public override AreaState State { get { return _stateArea; }  }
    //    public override AreaStyle Style  { get { return _styleArea; } }
    //    #endregion

    //    #region Constructor
    //    public Area(List<PointD> pointsArea, int Id) : base(pointsArea, Id)
    //    {
    //        this._stateArea = new AreaState(); 
    //        this._styleArea = new AreaStyle();
    //        this.ContxtMenuStrpPolygon.Items.Add("Add Vertex");
    //        CreateAristFundamentalBorder();
    //    }
    //    #endregion

    //    #region Internal Methods

    //    #region AddVertex
    //    internal void AddVertex(PointD clicPoint)
    //    {
    //        int next = 0;
    //        List<PointD> listPointstemp = new List<PointD>();

    //        if (this.Points.Count < 2)
    //        {
    //            return;
    //        }

    //        for (int i = 0; i <= this.Points.Count - 1; i++)      //--- Para no hacer esto podrias agregar al polygon sus aristas --- // y recorrer cada arista? 
    //        {

    //            PointD startPoint = this.Points[i];
    //            if (i == this.Points.Count - 1)
    //            {
    //                next = 0;
    //            }
    //            else
    //            {
    //                next = i + 1;
    //            }
    //            PointD endPoint = this.Points[next];

    //            listPointstemp.Add(startPoint);

    //            Boolean ExistPoint = Measures.DeterminePointArist(startPoint, endPoint, clicPoint, 3);   //---- Moficicar ya con el metodo agregado en la clase Straight ---
    //            if (ExistPoint)
    //            {
    //                listPointstemp.Add(clicPoint);
    //            }
    //        }

    //        this.Points = listPointstemp;
    //        Rebuild();
    //    }
    //    #endregion

    //    #region Remove Vertex
    //    internal void RemoveVertex(Vertex vertexd)    //--- Modification -----
    //    {
    //        if (vertexd.Id != -1)
    //        {
    //            List<PointD> points = this.Points;
    //            if (points.Count() > 3)
    //            {
    //                points.Remove(vertexd.PointVertex);
    //                this.Points = points;
    //                Rebuild();
    //            }
    //        }
    //    }
    //    #endregion

    //    #region Add Arist Reference
    //    internal void AddLineReference()
    //    {

    //    }
    //    #endregion

    //    #region Define SubArea
    //    internal void DefineSubArea(PointF mouseLocation)
    //    {
    //        subcount++;
    //        string nameId = $"SubArea" + subcount;
    //        SubAreasc.Add(new SubAreac(Points, subcount));
    //    }
    //    #endregion


    //    #region Update Area
    //    internal void UpdateArea()
    //    {
    //        UpdatePolygon();
    //        UpdateArists();
    //        //---- Actualizar los aristas fundamentales del area --- 
    //    }
    //    #endregion

    //    #region AddArist
    //    internal void AddAristFigure()
    //    {
    //        //--- Update Values ---
    //        //--- Agregar o queitar Aristas al border de la figura --
    //    }
    //    #endregion

    //    #endregion


    //    #region Private Methods

    //    #region Create Arist
    //    private void CreateArist(PointF startPoint, PointF endPoint)
    //    {

    //    }
    //    #endregion

    //    #region Update Arist
    //    private void UpdateArists()
    //    {
    //        PointD pLeftTop = this.PntsVertxBordr[0];
    //        PointD pRigthTop = this.PntsVertxBordr[1];
    //        PointD pRightButtm = this.PntsVertxBordr[2];
    //        PointD pLeftButtm = this.PntsVertxBordr[3];     //--- Inactive ---- 

    //        List<LengthLine> arisrtBorder = this.LinesAreas;      //----- Modification  -----

    //        foreach (LengthLine lengthLine in arisrtBorder)
    //        {
    //            if (Math.Abs(lengthLine.Id) % 2 == 0)
    //            {
    //                lengthLine.StartPoint = pLeftTop;
    //                lengthLine.EndPoint = pRigthTop;
    //            }
    //            else
    //            {
    //                lengthLine.StartPoint = pRigthTop;
    //                lengthLine.EndPoint = pRightButtm;
    //            }
    //            lengthLine.UpdateLengthLine();                     //------ Modification
    //        }
    //    }
    //    #endregion

    //    #region Create Arist Border
    //    private void CreateAristFundamentalBorder()               //------ Creata Lines to define SubAreas ---
    //    {
    //        List<LengthLine> listLengthSubareas = new List<LengthLine>();


    //        PointD pLeftTop = this.PntsVertxBordr[0];
    //        PointD pRigthTop = this.PntsVertxBordr[1];
    //        PointD pRightButtm = this.PntsVertxBordr[2];
    //        PointD pLeftButtm = this.PntsVertxBordr[3];
    //        //--- Estas estarna por defecto en el border --- Estas lineas siempre estarian presente en el Area ----



    //        //--- Implementation se tendria que implementar el patron de diseno  factory ---  

    //        LengthLine lineTop = new LengthLine(-1, pLeftTop, pRigthTop);
    //        LengthLine lineRight = new LengthLine(-2, pRigthTop, pRightButtm);
    //        LengthLine lineButtom = new LengthLine(-3, pRightButtm, pLeftButtm);
    //        LengthLine lineLeft = new LengthLine(-4, pLeftButtm, pLeftTop);



    //        this.LinesDefaultToDefine.Add(lineTop);
    //        this.LinesDefaultToDefine.Add(lineRight);
    //        this.LinesDefaultToDefine.Add(lineButtom);
    //        this.LinesDefaultToDefine.Add(lineLeft);

    //        //--- Primeras lineas moviles que subdiviran las primeras areas --- Antes de estos revisar el comportameinto cuando rotamos la figura ---

    //        LengthLine aristBsHrztl = new LengthLine(-2, pLeftTop, pRigthTop, -this.HieghtRglBorder / 2);
    //        LengthLine aristBsVrtcl = new LengthLine(-1, pLeftTop, pLeftButtm,  -this.WidhReglBorder / 2);
    //        LengthLine aristHztl = new LengthLine(0, pLeftTop, pRigthTop);
    //        LengthLine aristVtcl = new LengthLine(1, pRigthTop, pRightButtm);

    //        listLengthSubareas.Add(aristBsHrztl);
    //        listLengthSubareas.Add(aristBsVrtcl);
    //        listLengthSubareas.Add(aristHztl);
    //        listLengthSubareas.Add(aristVtcl);

    //        foreach (LengthLine arist in listLengthSubareas)  //--- Lines SubAreas --- 
    //        {
    //            arist.State.Delimiter = true;
    //            arist.State.VisibleName = false;    
    //            arist.State.VisibleTriangles = false;
    //            arist.State.VisiblePillars = false;
    //            arist.State.VisibleLength = false;
    //        }

    //        this.LinesAreas = listLengthSubareas; 

    //    }
    //    #endregion

    //    #endregion


    //    #region Internal Class

    //    #region StateStyle
    //    internal class StateStyleArea  
    //    {
    //        public Boolean VisibleAristsBorder { get; set; } = false;

    //    }
    //    #endregion

    //    internal class StateArea
    //    {
    //        public Boolean LockLocation { get; set; } = false;
    //        public Boolean LockForm { get; set; } = false;
    //        public Boolean ModifyProperties { get; set; } = false;

    //    }

    //    #endregion

    //}





        //internal class Arrowhead : ObjectElement
    //{

    //    #region Fields
    //    private ArrowheadStyle _styleArrow;
    //    private ArrowheadState _state;
    //    #endregion

    //    #region Properties

    //    #region Fundamental Properties
    //    public ArrowheadStyle Style { get { return _styleArrow; }  set { } } 
    //    public ArrowheadState State { get { return _state; } set { } } 
    //    public PointD Head { get; set; }
    //    public double Angle { get; set; }

    //    #endregion

    //    public List<PointD> Points { get; set; } = new List<PointD>();

    //    #endregion

    //    #region Constructor
    //    internal Arrowhead(int id, PointD point, double angle)
    //    {
    //        this.Id = id;
    //        this.Name = $"Arrowhead{1}";
    //        this.Location = point;
    //        this.Head = point;
    //        this.Angle = angle;
    //        this._state = new ArrowheadState();
    //        this._styleArrow = new ArrowheadStyle();
    //        this.Points = BuildArrow(this.Head, this.Angle);
    //    }
    //    #endregion


    //    #region Internal Methods

    //    #region Update Arrow
    //    public void UpdateArrowhead()
    //    {
    //        PointD head = this.Head;
    //        double angle = this.Angle;
    //        this.Location = this.Head;   //---- Review implementation ---
    //        this.Points = BuildArrow(head, angle);      //--- Se construye cada que se actualiza ---
    //    }
    //    #endregion

    //    #endregion

    //    #region Private Methods

    //    #region Build Arrowhead
    //    private List<PointD> BuildArrow(PointD head, double angle)        //--- Aqui es donde debemos hacer la correcciones del arrow ---
    //    {
    //        double width = this._styleArrow.Width;    //----- Aqui existe una combinacion Tendria que separse ----
    //        double height = this._styleArrow.Height;

    //        List<PointD> Triangle = new List<PointD>()
    //        {
    //            new PointD(head.X, head.Y),
    //            new PointD(head.X + height , head.Y - width/2),
    //            new PointD(head.X + height, head.Y + width/2)
    //        };

    //        Triangle = MatrixModel.MatrixRotationPoints(head, angle, Triangle);

    //        return Triangle;
    //    }
    //    #endregion

    //    #endregion


    //}








    //internal class LengthLine : Straight
    //{
    //    #region Fields
    //    private Arrowhead _arrowheadFirst;
    //    private Arrowhead _arrowheadSecond; 
    //    private Straight _pillarStart;
    //    private Straight _pillarEnd;
    //    private int _counter = 0;      //--- Este counter esta de mas, revisar bien la implementacion --
    //    #endregion

    //    #region Properties
    //    public double Space { get; set; }
    //    public double Angle { get; set; } 
    //    public Arrowhead ArrowheadFirst { get { return this._arrowheadFirst; } set { } }
    //    public Arrowhead ArrowheadSecond { get { return this._arrowheadSecond; } set { } }
    //    public ContextMenuStrip ContextMenu { get; set; } = new ContextMenuStrip();
    //    public override LengthLineState State { get;} 
    //    public override LengthLineStyle Style { get; } 
    //    public Straight PillarStart { get { return this._pillarStart; } set { } }
    //    public Straight PillarEnd { get { return this._pillarEnd; } set { } }
    //    #endregion

    //    #region Constructor
    //    internal LengthLine(int id, PointD startPoint, PointD endPoint, double space = 0) : base(id, startPoint, endPoint)
    //    {
    //        this.Id = id;
    //        this.Name = $"LengthLine{id}";
    //        this.Space = space;
    //        this.Style = new LengthLineStyle();
    //        this.State = new LengthLineState();
    //        this._pillarStart = new Straight(-1, new PointD(), new PointD());  
    //        this._pillarEnd = new Straight(-1, new PointD(), new PointD());    
    //        this.Angle = CalculateAngle(startPoint, endPoint);
    //        double angle = this.Angle;  
    //        DisplacementWihtSpace(startPoint, endPoint, space, angle);
    //        this._arrowheadFirst = BuildArrowhead(this.StartPoint, angle);
    //        this._arrowheadSecond = BuildArrowhead(this.EndPoint, angle + Math.PI);  //--- Review this implmentation, puede que este causando el pixeleo de lineas al rotar la forma
    //    }
    //    #endregion

    //    #region Methods

    //    #region Internal Methods
    //    #region UpdateLengthLine
    //    internal void UpdateLengthLine()
    //    {
    //        PointD startPnt = this.StartPoint;
    //        PointD endPnt = this.EndPoint;
    //        this.Angle = CalculateAngle(startPnt, endPnt);
    //        double space = this.Space;
    //        double angle = this.Angle;   
    //        DisplacementWihtSpace(startPnt, endPnt, space, angle);
    //        this._arrowheadFirst.Head = this.StartPoint;
    //        this._arrowheadFirst.Angle = angle;
    //        this._arrowheadSecond.Head = this.EndPoint;
    //        this._arrowheadSecond.Angle = angle + MathF.PI ;
    //        this._arrowheadFirst.UpdateArrowhead();
    //        this._arrowheadSecond.UpdateArrowhead();
    //    }
    //    #endregion

    //    #endregion

    //    #region Private Methods

    //    #region Build Arrowhead
    //    private Arrowhead BuildArrowhead(PointD headArrow, double angle)   //--- Sepate Class ----
    //    {
    //        this._counter++;
    //        Arrowhead arrowhead = new Arrowhead(this._counter, headArrow, angle);
    //        return arrowhead;
    //    }

    //    private Arrowhead BuildFisrtArrow(PointF pointHead)
    //    {
    //        return new Arrowhead(-1, new PointD(), 0);
    //    }

    //    #endregion

    //    #region Displacement
    //    private void DisplacementWihtSpace(PointD start, PointD end, double space, double angle)
    //    {
    //        double DeltaX = space * Math.Sin(angle);
    //        double DeltaY = space * Math.Cos(angle);
    //        PointD newStart = new PointD(start.X + DeltaX, start.Y - DeltaY);
    //        PointD newEnd = new PointD(end.X + DeltaX, end.Y - DeltaY);
    //        this._pillarStart = new Straight(0, this.StartPoint, newStart);  //--- Creacion cada que se ejecuta el metodo
    //        this._pillarEnd = new Straight(1, this.EndPoint, newEnd);         
    //        this.StartPoint = newStart;
    //        this.EndPoint = newEnd;           
    //        UpdateStraight();
    //    }
    //    #endregion

    //    #region Calculate Angle
    //    private double CalculateAngle(PointD start, PointD end)
    //    {
    //        double angle = Math.Atan2(end.Y - start.Y, end.X - start.X);
    //        return angle;
    //    }
    //    #endregion

    //    #endregion

    //    #endregion
    //}








    //internal class Vertex : ObjectElement
    //{

    //    #region Fields 
    //    private VertexState _stateVertex;
    //    private VertexStyle _styleVertex; 
    //    #endregion

    //    #region Properties
    //    #region Fundamental Properties
    //    public int Id { get; set; }
    //    public string Name { get; set; }
    //    public PointD Location { get; set; }
    //    public PointD PointCenter { get; set; }
    //    public VertexStyle Style { get { return this._styleVertex; } set { } }
    //    public VertexState State { get { return this._stateVertex; } set { } } 
    //    #endregion

    //    public PointD PointVertex { get; set; } = new PointD(); 
    //    public RectangleF RectangleCircunfnc { get; set; } = new RectangleF();
    //    public RectangleF RectangleCircle { get; set; } = new RectangleF();
    //    public RectangleF RectangleBorder { get; set; } = new RectangleF();
    //    #endregion

    //    #region Constructor
    //    public Vertex(PointD point, int id)
    //    {
    //        this.Id = id;
    //        this.Name = $"Vertex{id}";
    //        this.PointVertex = point;
    //        this._stateVertex = new VertexState();
    //        this._styleVertex = new VertexStyle();
    //        this.RectangleCircunfnc = DefineCircumference(point);
    //        this.RectangleCircle = DefineCircle(point);
    //        this.RectangleBorder = DefineCircumference(point);
    //    }
    //    #endregion


    //    #region Internal Methods 

    //    #region Update Vertex
    //    internal void UpdateVertex()   
    //    {
    //        PointD point = this.PointVertex;
    //        RectangleCircunfnc = DefineCircumference(point);
    //        RectangleCircle = DefineCircle(point);
    //        RectangleBorder = DefineCircumference(point);
    //    }
    //    #endregion

    //    #region Clone
    //    internal Vertex Clone()
    //    {
    //        this._styleVertex.Clone();                   //---- Review this implementation ----
    //        return (Vertex)this.MemberwiseClone();       //---- Review this implementation ----
    //    }
    //    #endregion

    //    #endregion

    //    #region Private Methods


    //    #region Define Circunference
    //    private RectangleF DefineCircumference(PointD pointd)
    //    {
    //        PointF point = new PointF((float)pointd.X, (float)pointd.Y);
    //        float sizePoint = this._styleVertex.SizeCircunference;
    //        RectangleF circunference = new RectangleF(point.X - (sizePoint / 2), point.Y - (sizePoint / 2), sizePoint, sizePoint); 
    //        return circunference;
    //    }
    //    #endregion

    //    #region Define Circle
    //    private RectangleF DefineCircle(PointD pointd)
    //    {
    //        PointF point = new PointF((float)pointd.X, (float)pointd.Y);  
    //        float sizePoint = this._styleVertex.SizeCircle;
    //        RectangleF circle = new RectangleF(point.X - (sizePoint / 2), point.Y - (sizePoint / 2), sizePoint, sizePoint);
    //        return circle;
    //    }
    //    #endregion
    //    #endregion

    //}


    

    //internal class Line : Straight  
    //{

    //    #region Fields 
    //    private ContextMenuStrip _contextMenuStrip;
    //    private LineState _stateLine;
    //    private LineStyle _styleLine;
    //    #endregion

    //    #region Properties
    //    public double Angle { get; set; }
    //    #region Override Properties
    //    public override LineState State { get { return this._stateLine; }  }
    //    public override LineStyle Style { get { return this._styleLine; } }
    //    #endregion

    //    #endregion

    //    #region Constructor
    //    public Line (int id, PointD startPoint, PointD endPoint) : base (id, startPoint, endPoint)
    //    {
    //        this.Name = $"Line{id}";
    //        this._contextMenuStrip = new ContextMenuStrip();
    //        this.Angle = CalculateAngle(startPoint, endPoint);
    //        this._stateLine = new LineState();
    //        this._styleLine = new LineStyle();
    //    }
    //    #endregion

    //    #region Methods

    //    #region Public Methods
    //    #endregion

    //    #region Internal Methods
    //    internal void UpdateLine()
    //    {
    //        UpdateStraight();
    //        this.Angle = CalculateAngle(this.StartPoint, this.EndPoint);
    //    }
    //    #endregion

    //    #region Private Methods
    //    private double CalculateAngle(PointD start, PointD end)
    //    {
    //        double angle = Math.Atan2(end.Y - start.Y, end.X - start.X);
    //        return angle;
    //    }
    //    #endregion

    //    #endregion


    //}



//namespace CadDesigner.ModelsFundamental
//{
//    internal class Straight : ObjectElement
//    {
//        #region Fields
//        private PointD _startPoint = new PointD();
//        private PointD _endPoint = new PointD();
//        private StraightStyle _straightStyle;
//        private StraightState _straightState;
//        private ContextMenuStrip _contextMenuStrip = new ContextMenuStrip();
//        #endregion

//        #region Properties
//        public double Lenght { get; set; }
//        public PointD StartPoint { get { return this._startPoint; } set { this._startPoint = value; } }
//        public PointD EndPoint { get { return this._endPoint; } set { this._endPoint = value; } }
//        public double Slope { get; set; }
//        public virtual StraightStyle Style { get { return this._straightStyle; } }
//        public virtual StraightState State { get { return this._straightState; } }
//        public virtual ContextMenuStrip ContextMenuStrip { get { return this._contextMenuStrip; } set { this._contextMenuStrip = value; } } 
//        #endregion

//        #region Constructor
//        internal Straight(int id, PointD startPoint, PointD endPoint)
//        {
//            #region Initialize Properties Fundamental
//            this.Id = id;
//            this.Name = $"Straight{id}";
//            this.Location = startPoint;
//            this.PointCenter = GetPointMedium(startPoint, endPoint);
//            #endregion
//            this.StartPoint = startPoint;
//            this.EndPoint = endPoint;
//            this.Lenght = GetLength(startPoint, endPoint);
//            this.Slope = CalculateSlop(startPoint, endPoint);
//            this._straightStyle = new StraightStyle();
//            this._straightState = new StraightState();
//            this.ContextMenuStrip = new ContextMenuStrip();
//        }
//        #endregion

//        #region Methods

//        #region Internal Methods

//        #region Update Straight
//        public void UpdateStraight()
//        {
//            PointD startPoint = this.StartPoint;
//            PointD endPoint = this.EndPoint;
//            this.Location = this.StartPoint;
//            this.PointCenter = GetPointMedium(startPoint, endPoint);
//            this.Lenght = GetLength(startPoint, endPoint);
//            this.Slope = CalculateSlop(startPoint, endPoint);
//        }
//        #endregion

//        #region Determine Exists Point
//        internal Boolean DeterminExistPoint(PointD point, float tolerance)
//        {
//            PointD startPoint = this.StartPoint;
//            PointD endPoint = this.EndPoint;
//            double distanceTotal = GetLength(startPoint, endPoint);
//            double distanceStart = GetLength(startPoint, point);
//            double distanceEnd = GetLength(endPoint, point);

//            if (distanceStart + distanceEnd <= distanceTotal + tolerance && distanceStart + distanceEnd >= distanceTotal - tolerance)
//            {
//                return true;
//            }
//            else
//            {
//                return false;
//            }
                
//        }
//        #endregion

//        #region Determine Ecuation (Inactive)
//        internal float Ecuation(PointF start, PointF end, PointF location)     //--- Review Logic and ecuation ----
//        {
//            PointF newPoint = new PointF();
//            float X = location.X;
//            float Y = 0;

//            if ((end.X - start.X) == 0)
//            {
//                newPoint = new PointF(location.X, start.Y);
//            }
//            else
//            {
//                Y = ((end.Y - start.Y) / (end.X - start.X) * (X - start.X)) + start.Y;
//                newPoint = new PointF(start.X, Y);
//            }

//            return Y;
//        }

//        #endregion 

//        #endregion

//        #region Private Methods
//        #region Get Distance Line
//        private double GetLength(PointD point1, PointD point2)
//        {
//            double distanciaX = point1.X - point2.X;
//            double distanciaY = point1.Y - point2.Y;
//            return Math.Sqrt(Math.Pow(distanciaX, 2) + Math.Pow(distanciaY, 2));
//        }
//        #endregion

//        #region Get Point Medium
//        private PointD GetPointMedium(PointD startPoint, PointD endPoint)
//        {
//            double pX = (startPoint.X + endPoint.X) / 2;
//            double pY = (startPoint.Y + endPoint.Y) / 2;
//            return new PointD(pX, pY);
//        }
//        #endregion

//        #region Calculate Slope
//        private double CalculateSlop(PointD start, PointD end)
//        {
//            if (end.Y - start.Y == 0)
//                return 0;
//            if (end.X - start.X == 0)
//                return float.NaN;
//            else
//                return (end.Y - start.Y) / (end.X - start.X);
//        }
//        #endregion

//        #endregion

//        #endregion
//    }
//}







    //internal class Vertex : ObjectElement
    //{
    //    #region Fields 
    //    private VertexState _stateVertex;
    //    private VertexStyle _styleVertex;
    //    private double _size;
    //    private ContextMenuStrip _contexMenu;
    //    #endregion

    //    #region Properties
    //    public virtual VertexStyle Style { get { return this._styleVertex; } }
    //    public virtual VertexState State { get { return this._stateVertex; } }
    //    public RectangleF CirunferenceLight { get; set; } = new RectangleF();
    //    public RectangleF Circunference { get; set; } = new RectangleF();          
    //    public RectangleF Circle { get; set; } = new RectangleF();
    //    public RectangleF Border { get; set; } = new RectangleF();
    //    public PointD Point { get; set; } = new PointD();
    //    public double Size { get { return this._size; } set { if (value < 1) { throw new System.Exception("The size value cannont be less than 1"); } else { this._size = value; } } }
    //    public ContextMenuStrip ContextMenu { get { return this._contexMenu; } }
    //    #endregion

    //    #region Constructor
    //    public Vertex(PointD point, int id)
    //    {
    //        #region Initialize Properties Fundamental
    //        this.Id = id;
    //        this.Name = $"Vertex {id}";
    //        this.Location = point;
    //        this.PointCenter = point;
    //        #endregion

    //        this.Point = point;
    //        this._size = 12;
    //        this.Circle = BuiltCircle(point, this._size);
    //        this.Circunference = BuiltCircle(point, this._size + 2);
    //        this.Border = BuiltCircle(point, this._size + 2);
    //        this.CirunferenceLight = BuiltCircle(point, this._size + 4);
    //        this._stateVertex = new VertexState();
    //        this._styleVertex = new VertexStyle();
    //        this._contexMenu = new ContextMenuStrip();
    //    }
    //    #endregion

    //    #region Internal Methods 

    //    #region Update Vertex (Check Function)
    //    internal void UpdateVertex() 
    //    {
    //        PointD pointNew = this.Point;
    //        double sizeNew = this._size;

    //        #region Fundamental Properties
    //        this.Location = pointNew;
    //        this.PointCenter = pointNew;
    //        #endregion

    //        this.Circle = BuiltCircle(pointNew, sizeNew);
    //        this.Circunference = BuiltCircle(pointNew, sizeNew + 2);
    //        this.Border = BuiltCircle(pointNew, sizeNew + 2);
    //        this.CirunferenceLight = BuiltCircle(pointNew, sizeNew + 4);
    //    }
    //    #endregion

    //    #endregion

    //    #region Private Methods

    //    #region BuildCircle
    //    private RectangleF BuiltCircle(PointD point, double size)
    //    {
    //        float X = (float)point.X - ((float)size / 2);
    //        float Y = (float)point.Y - ((float)size / 2);   
    //        float sizeF = (float)size;  
    //        RectangleF circle = new RectangleF(X, Y, sizeF, sizeF);
    //        return circle;
    //    }
    //    #endregion

    //    #region Clone   (Inactive)
    //    internal Vertex Clone()
    //    {
    //        this._styleVertex.Clone();
    //        return (Vertex)this.MemberwiseClone();
    //    }
    //    #endregion

    //    #region Code commented
    //    //#region Define Circunference (Inactive)
    //    //private RectangleF GetCircunference(PointD pointd)   
    //    //{
    //    //    PointF point = new PointF((float)pointd.X, (float)pointd.Y);
    //    //    float sizePoint = this._styleVertex.SizeCircunference;         //--- Se estaria inyectando el valor del tama;o  este sera dependiente del metodo que se llame
    //    //    RectangleF circunference = new RectangleF(point.X - (sizePoint / 2), point.Y - (sizePoint / 2), sizePoint, sizePoint);
    //    //    return circunference;
    //    //}
    //    //#endregion

    //    //#region Define Circle   (Inactive)
    //    //private RectangleF GetCircle(PointD pointd)
    //    //{
    //    //    PointF point = new PointF((float)pointd.X, (float)pointd.Y);
    //    //    float sizePoint = this._styleVertex.SizeCircle;
    //    //    RectangleF circle = new RectangleF(point.X - (sizePoint / 2), point.Y - (sizePoint / 2), sizePoint, sizePoint);
    //    //    return circle;
    //    //}
    //    //#endregion
    //    #endregion

    //    #endregion
    //}




//using CadDesigner.ModelsFundamental;
//using CadDesigner.StatesElement;
//using CadDesigner.Styles;
//using System;
//using System.Collections.Generic;
//using System.Linq;
//using System.Text;
//using System.Threading.Tasks;
//using System.Windows.Forms;

//namespace CadDesigner.ModelsObject
//{
//    internal class Line : Straight     //---- Las lineas estaran compuestas por vertices y que se podran ocultar y ver segun depeneda la solicitud del usuario ---
//    {

//        #region Fields 
//        private ContextMenuStrip _contextMenuStrip;
//        private LineState _stateLine;
//        private LineStyle _styleLine;
//        #endregion

//        #region Properties
//        public double Angle { get; set; }
//        #region Override Properties
//        public override LineState State { get { return this._stateLine; } }
//        public override LineStyle Style { get { return this._styleLine; } }
//        #endregion

//        #endregion

//        #region Constructor
//        public Line(int id, PointD startPoint, PointD endPoint) : base(id, startPoint, endPoint)
//        {
//            this.Name = $"Line{id}";
//            this._contextMenuStrip = new ContextMenuStrip();
//            this.Angle = CalculateAngle(startPoint, endPoint);
//            this._stateLine = new LineState();
//            this._styleLine = new LineStyle();
//        }
//        #endregion

//        #region Methods

//        #region Public Methods
//        #endregion

//        #region Internal Methods
//        internal void UpdateLine()
//        {
//            UpdateStraight();
//            this.Angle = CalculateAngle(this.StartPoint, this.EndPoint);
//        }
//        #endregion

//        #region Private Methods
//        private double CalculateAngle(PointD start, PointD end)
//        {
//            double angle = Math.Atan2(end.Y - start.Y, end.X - start.X);
//            return angle;
//        }
//        #endregion

//        #endregion


//    }
//}






//namespace CadDesigner.Styles
//{
//    internal class ArrowheadStyle : IStyle
//    {
//        #region Properties
//        public Brush Arrowhead { get; set; } = Brushes.Black;
//        public Brush ArrowHeadLiht { get; set; } = Brushes.Blue;
//        public float Width { get; set; } = 6f;
//        public float Height { get; set; } = 12f;

//        #endregion

//        public IStyle Clone()
//        {
//            throw new NotImplementedException();
//        }
//    }
//}









//namespace CadDesigner.Styles
//{
//    internal class LengthLineStyle : StraightStyle
//    {
//        #region Properties
//        public Brush brushTriangleArist { get; set; } = Brushes.Black;
//        public float WidthTriangle { get; set; } = 6f;
//        public float HeightTriangle { get; set; } = 12f;
//        #endregion

//        #region Methods
//        internal LengthLineStyle Clone() 
//        {
//            return (LengthLineStyle)this.MemberwiseClone();
//        }

//        #endregion
//    }
//}







//namespace CadDesigner.Styles
//{
//    internal class PolygonStyle : IStyle
//    {
//        #region Properties
//        public Color ColorPolygon { get; set; } = ColorTranslator.FromHtml("#2980b9");
//        public Brush BrushPolygon { get; set; } = Brushes.LightGray;
//        public Color ColorPenLine { get; set; } = Color.Black; // ColorTranslator.FromHtml("#2980b9");
//        public float SizePen { get; set; } = 2f;       
//        public float SizePenBash { get; set; }    //--- To implement ---
//        public Pen PenLine { get; set; }
//        public Color ColorPointVert { get; set; } = ColorTranslator.FromHtml("#2e86de");
//        public Brush BrushPointVert { get; set; }
//        public Brush BrushCirunferenceVert { get; set; } = Brushes.Black;
//        public Font FontlighBorder { get; set; } = new Font("Arial", 8, FontStyle.Regular);
//        public string StringLightBorder { get; set; } = "x";
//        public Brush BrushLigh { get; set; } = Brushes.Blue;     //--- Modification ---
//        public Pen PenArisTBorder { get; set; } = new Pen(Color.Green, 2);
//        public Brush BrushVertexBorder { get; set; } = Brushes.Gray;
//        public Brush BrushCircunfcVertxBord { get; set; } = Brushes.Black; 
//        public Pen PenLinePontRotation { get; set; } = new Pen(Color.Black, 1);
//        public Color ColorBorderVertex { get; set; } = Color.Transparent;
//        public Font FontTextFigure { get; set; } = new Font("Arial", 9, FontStyle.Regular); 
//        public Brush BrushTextFigure { get; set; } = Brushes.Black;

//        #endregion

//        #region Construntor
//        public PolygonStyle()
//        {
//            PenLine = new Pen(ColorPenLine, SizePen);
//            BrushPointVert = new SolidBrush(ColorPointVert);
//        }
//        #endregion

//        #region Methods
//        internal PolygonStyle Clone()
//        {
//            return (PolygonStyle)MemberwiseClone();
//        }

//        IStyle IStyle.Clone()
//        {
//            throw new NotImplementedException();
//        }
//        #endregion

//    }
//}







//namespace CadDesigner.Styles
//{
//    internal class PolygonStyle : IStyle
//    {
//        #region Properties
//        public Color ColorPolygon { get; set; } = ColorTranslator.FromHtml("#2980b9");
//        public Brush BrushPolygon { get; set; } = Brushes.LightGray;
//        public Color ColorPenLine { get; set; } = Color.Black; // ColorTranslator.FromHtml("#2980b9");
//        public float SizePen { get; set; } = 2f;       
//        public float SizePenBash { get; set; }    //--- To implement ---
//        public Pen PenLine { get; set; }
//        public Color ColorPointVert { get; set; } = ColorTranslator.FromHtml("#2e86de");
//        public Brush BrushPointVert { get; set; }
//        public Brush BrushCirunferenceVert { get; set; } = Brushes.Black;
//        public Font FontlighBorder { get; set; } = new Font("Arial", 8, FontStyle.Regular);
//        public string StringLightBorder { get; set; } = "x";
//        public Brush BrushLigh { get; set; } = Brushes.Blue;     //--- Modification ---
//        public Pen PenArisTBorder { get; set; } = new Pen(Color.Green, 2);
//        public Brush BrushVertexBorder { get; set; } = Brushes.Gray;
//        public Brush BrushCircunfcVertxBord { get; set; } = Brushes.Black; 
//        public Pen PenLinePontRotation { get; set; } = new Pen(Color.Black, 1);
//        public Color ColorBorderVertex { get; set; } = Color.Transparent;
//        public Font FontTextFigure { get; set; } = new Font("Arial", 9, FontStyle.Regular); 
//        public Brush BrushTextFigure { get; set; } = Brushes.Black;

//        #endregion

//        #region Construntor
//        public PolygonStyle()
//        {
//            PenLine = new Pen(ColorPenLine, SizePen);
//            BrushPointVert = new SolidBrush(ColorPointVert);
//        }
//        #endregion

//        #region Methods
//        internal PolygonStyle Clone()
//        {
//            return (PolygonStyle)MemberwiseClone();
//        }

//        IStyle IStyle.Clone()
//        {
//            throw new NotImplementedException();
//        }
//        #endregion

//    }
//}









//namespace CadDesigner.Styles
//{
//    internal class PolygonStyle : IStyle
//    {
//        #region Properties
//        public Color ColorPolygon { get; set; } = ColorTranslator.FromHtml("#2980b9");
//        public Brush BrushPolygon { get; set; } = Brushes.LightGray;
//        public Color ColorPenLine { get; set; } = Color.Black; // ColorTranslator.FromHtml("#2980b9");
//        public float SizePen { get; set; } = 2f;       
//        public float SizePenBash { get; set; }    //--- To implement ---
//        public Pen PenLine { get; set; }
//        public Color ColorPointVert { get; set; } = ColorTranslator.FromHtml("#2e86de");
//        public Brush BrushPointVert { get; set; }
//        public Brush BrushCirunferenceVert { get; set; } = Brushes.Black;
//        public Font FontlighBorder { get; set; } = new Font("Arial", 8, FontStyle.Regular);
//        public string StringLightBorder { get; set; } = "x";
//        public Brush BrushLigh { get; set; } = Brushes.Blue;     //--- Modification ---
//        public Pen PenArisTBorder { get; set; } = new Pen(Color.Green, 2);
//        public Brush BrushVertexBorder { get; set; } = Brushes.Gray;
//        public Brush BrushCircunfcVertxBord { get; set; } = Brushes.Black; 
//        public Pen PenLinePontRotation { get; set; } = new Pen(Color.Black, 1);
//        public Color ColorBorderVertex { get; set; } = Color.Transparent;
//        public Font FontTextFigure { get; set; } = new Font("Arial", 9, FontStyle.Regular); 
//        public Brush BrushTextFigure { get; set; } = Brushes.Black;

//        #endregion

//        #region Construntor
//        public PolygonStyle()
//        {
//            PenLine = new Pen(ColorPenLine, SizePen);
//            BrushPointVert = new SolidBrush(ColorPointVert);
//        }
//        #endregion

//        #region Methods
//        internal PolygonStyle Clone()
//        {
//            return (PolygonStyle)MemberwiseClone();
//        }

//        IStyle IStyle.Clone()
//        {
//            throw new NotImplementedException();
//        }
//        #endregion

//    }
//}










//namespace CadDesigner.LogicalService
//{
//    internal class ButtonLogic
//    {
//        #region Fields
//        private States state;
//        #endregion

//        #region Constructor 
//        public ButtonLogic(States state)
//        {
//            this.state = state;
//        }
//        #endregion

//        #region Internal Methods

//        //--- Reapair the States Machine ---

//        #region MouseDow
//        internal void MouseDown(MouseEventArgs e)
//        {
//            if (e.Button == MouseButtons.Left)
//            {
//                ButtonLeftMouse(e);
//            }

//            if (e.Button == MouseButtons.Right)
//            {
//                state.isAdddingVertex = false;
                
//            }

//        }

//        #endregion

//        #region Mouse Mouve
//        internal void MouseMove(MouseEventArgs e)
//        {
//            Boolean dragginFigure = state.isDraggingFigure;
//            Boolean dragginVertexFig = state.isDraggingVertex;
//            Boolean dragginArist = state.isDraggingArist;
//            PointD loctionM = new PointD(e.Location.X, e.Location.Y);   //e.Location;
//            PointD prevLoctionVtx = state.PreviousLoctinVertx;
//            float posX = e.Location.X;
//            float posY = e.Location.Y;

//            if (dragginFigure)
//            {
//                PointD prevLocation = state.PreviousLocation;
//                PointD pointDiference = new PointD(loctionM.X - prevLocation.X, loctionM.Y - prevLocation.Y);
//                PointD displacement = new PointD(pointDiference.X - state.OffsetArea.X, pointDiference.Y - state.OffsetArea.Y);
//                List<PointD> pointsCurrent = state.AreaCurrent.Points;
//                state.AreaCurrent.Points = Displacementc.Movefigure(displacement, pointsCurrent);  
//                state.AreaCurrent.UpdateArea();
//                state.pictureBox.Refresh();
//                PointF pointtemp = state.AreaCurrent.GraphcsPath.GetBounds().Location;
//                state.PreviousLocation = new PointD(pointtemp.X, pointtemp.Y);
//            }

//            if (dragginVertexFig) 
//            {
//                Vertex vertexCurrnt = state.VertexCurrent;
//                PointF pointTemp = vertexCurrnt.Border.Location;   //--- Esta location del border del verice, posiblemente cuando estamos arrastrando en el update estamos actulizando estos valores
//                PointD pointVertex = new PointD(pointTemp.X, pointTemp.Y);
//                int idVertx = vertexCurrnt.Id;

//                if(idVertx != -1)   
//                {
//                    PointD diferencVertex = new PointD(loctionM.X - prevLoctionVtx.X, loctionM.Y - prevLoctionVtx.Y);   //--- Talvez el probrlema este en el offset ---
//                    state.AreaCurrent.Points[idVertx] = new PointD(pointVertex.X + diferencVertex.X, pointVertex.Y + diferencVertex.Y);
//                    //---- Es en este punto donde debemos hacer la verificacion de los puntos --- 
//                    //--- Vamos a construir un Metodo que nos ayude a verficar la posicion del vertice este no debera atravesar los aristas principales y nodebera existir interseccion de Aristas ---
//                    //--- Creo que vale la pena declarar una clase aparte de las Length lines, como aristas, en teoria seria la mismas clases pero defirentes funciones 
//                    //--- Ls Length lines seran objetos libres y los aristas estaran siempre ligados a una polygon. 

//                    state.PreviousLoctinVertx = pointVertex;
//                    state.AreaCurrent.UpdateArea();      //---Sera la implementacion correcta ??? ---- 
//                    state.pictureBox.Refresh();
//                }
//            }

//            if (dragginArist)
//            {
//                LengthLine lengthLineC = state.LengthLineCurrent;
//                lengthLineC = Displacementc.DisplacementArist(new PointD(e.Location.X, e.Location.Y), lengthLineC);   //---- Este metodo deberia corresponder al propio arista ---
//                state.AreaCurrent.LengthLinesMeasures[lengthLineC.Id] = lengthLineC;    
//                state.AreaCurrent.UpdateArea();
//                state.pictureBox.Refresh();
//            }
           
//        }
//        #endregion

//        #region Mouse Up
//        internal void MouseUp(MouseEventArgs e)
//        {
//            this.state.isDraggingFigure = false;
//            this.state.isDraggingVertex = false;
//            this.state.isDraggingPlane = false;
//            this.state.isDraggingVertexBorder = false;
//            this.state.isDraggingArist = false;
//        }
//        #endregion

//        #endregion


//        #region Private Methods


//        #region ButtonLeftMouse
//        private void ButtonLeftMouse(MouseEventArgs e) 
//        {
//            List<ObjectElement> listObjects = ElementsCollection.ObjectElements;

//            if (listObjects.Any())
//            {
//                List<Area> areas = ElementsCollection.Areas;

//                if (areas.Any())
//                {
//                    OffBorderArea(areas);

//                    if (state.AreaCurrent != null)
//                    {
//                        if (!FindLineMeasure(state, e))
//                        {
//                            bool stateMoveVertxFig = state.controlsProperties.States.ModifyingVertx;

//                            if (stateMoveVertxFig)
//                            {
//                                state.isDraggingArist = false;
//                                ModifiVertex(state, e);            //El posible error que se esta presentando es que estamos modificando so valor de posicion solo con el clik cuando tendria que estar en MouseMove ---
//                            }
//                            else
//                            {
//                                DetermineArea(state, e, areas);
//                            }
//                        }
//                    }
//                    else
//                    {
//                        DetermineArea(state, e, areas);
//                    }

//                    state.pictureBox.Refresh();
//                }

//            }
//        }
//        #endregion

//        #region Determine Area
//        private void DetermineArea(States state, MouseEventArgs e, List<Area> areas)
//        {
//            Boolean stateMovVerxFig = state.controlsProperties.States.ModifyingVertx;    //--- Estamos preguntando si se esta modificando el vertice ----

//            List<Area> areasCurrent = areas.Where(area => area.GraphcsPath.IsVisible(e.Location)).ToList();

//            if (areasCurrent.Count() > 0)     //--- Aquie estariamos preguntando por los poligonos existentes ----  Para el caso de cuando se pretenda dibujar mediante liena
//            {

//                state.AreaCurrent = areasCurrent.Last();     //---- Asiganacion del Area current, en este caso lo que vamos a considerar ---

//                if (state.controlsProperties.States.DefiningAreas)   //--- Se estan definiendo las areas ---
//                {
//                    state.AreaCurrent.State.VisibleBorder = false;
//                    state.isDraggingFigure = false;
//                }
//                else
//                {
//                    state.AreaCurrent.State.VisibleBorder = true;
//                    state.isDraggingFigure = true;
//                }

//                state.AreaCurrent.State.VisibleLightBorder = false;
//                PointF valueTemp = state.AreaCurrent.GraphcsPath.GetBounds().Location;    //---- Modification ----
//                PointD locationCurrent = new PointD(valueTemp.X, valueTemp.Y);
//                state.OffsetArea = Displacementc.CalculateOffset(locationCurrent, e.Location); 
//                state.PreviousLocation = locationCurrent;
//            }
//            else if (!stateMovVerxFig)
//            {
//                state.AreaCurrent = null;
//            }
            
//        }
//        #endregion

//        #region ModifiVertex
//        private void ModifiVertex(States state, MouseEventArgs e)
//        {
//            state.isDraggingFigure = false;
//            state.isDraggingVertexBorder = false;
//            state.isDraggingArist = false;
//            state.isDraggingVertex = true;
//            state.AreaCurrent.State.VisibleBorder = false;

//            Area areaCurrnt = state.AreaCurrent;                                  
//            Vertex vertexCurrent = areaCurrnt.SelecVertexFigure(e.Location);   
//            state.VertexCurrent = vertexCurrent;   
//            PointF pointTem = vertexCurrent.Border.Location;              //---- Modification
//            state.PreviousLoctinVertx = new PointD(pointTem.X, pointTem.Y);

//            if (state.isAdddingVertex)
//            {
//                state.isDraggingVertex = false;
//                state.AreaCurrent.AddVertex(new PointD(e.Location.X, e.Location.Y));   //e.Location);
//            }
//            if (state.isErasingVertex)
//            {
//                state.isDraggingVertex = false;
//                state.AreaCurrent.RemoveVertex(state.VertexCurrent);
//            }

//        }
//        #endregion

//        #region Determine Arist Measure
//        private Boolean FindLineMeasure(States state, MouseEventArgs e)    //--- Determine Arist ---
//        {
//            Boolean stateView = state.AreaCurrent.State.VisibleLinesMessuare;
//            Boolean aristExist = false;
//            List<LengthLine> lengthLines = state.AreaCurrent.LengthLinesMeasures;

//            List<LengthLine> LengthLineQuery = lengthLines.Where(l => l.State.VisibleLightLine = true).ToList();
//            foreach( LengthLine lengthLine in LengthLineQuery)
//            {
//                lengthLine.State.VisibleLightLine = false;
//            }

//            if (stateView) 
//            {
//                state.LengthLineCurrent = state.AreaCurrent.SelectLengthLineBorder(new PointD(e.Location.X, e.Location.Y)); 

//                if (state.LengthLineCurrent.Id != -1)
//                {
//                    aristExist = true;
//                    state.isDraggingArist = true;
//                    state.LengthLineCurrent.State.VisibleLightLine = true;
//                }
//                else
//                {
//                    state.isDraggingArist = false;
//                    aristExist = false;
//                }
//            }

//            return aristExist;

//        }
//        #endregion

//        #region Determine Arist Border   (Inactive)
//        private LengthLine DetermineAristBorder()   
//        {
//            //List<Aristc> aristHztl = state.AreaCurrent.AristsHrzntlLst;
//            //List<Aristc> aristVtcl = state.AreaCurrent.AristsVrtclLst;
//            //List<Aristc> aristBase = state.AreaCurrent.AristsBaseLst;


//            //---- Se tendiran que unificar, solo poniendo un contador a quellos aristas que estan afuera de la base ----
//            //---- Esto se podria resilviendo por numeros pares e impares, los pares sera aqquellos aristas verticales ---- 



//            //foreach (Aristc arist  in aristHztl)
//            //{

//            //}

//            //foreach (Aristc arist in aristVtcl)
//            //{

//            //}

//            //foreach (Aristc arist in aristBase)
//            //{

//            //}

//            return new LengthLine(-1, new PointD(), new PointD());
//        }
//        #endregion

//        #region Off Border
//        private void OffBorderArea(List<Area> areas)
//        {
//            List<Area> queryAreas = areas.Where(a => a.State.VisibleBorder = true).ToList();
//            foreach (Area area in queryAreas)
//            {
//                area.State.VisibleBorder = false;
//            }
//        }
//        #endregion

//        #endregion

//    }
//}





//namespace CadDesigner.LogicalService
//{
//    internal class PaintCls
//    {
//        #region Fields
//        private Graphics graphics;
//        private PictureBox pictureBox;
//        private static Rectangle screenSize = Screen.PrimaryScreen.Bounds;
//        #endregion

//        #region Constructor
//        public PaintCls(Graphics graphics, PictureBox picturBox)
//        {
//            graphics.SmoothingMode = SmoothingMode.AntiAlias;
//            graphics.TextRenderingHint = TextRenderingHint.AntiAlias;
//            this.pictureBox = picturBox;
//            this.graphics = graphics;
//        }
//        #endregion

//        //--- Estos metodos podrian ser estaticos -----
//        //--- Revisar el tema de graphis, como mencionamos esta calse solo debe pintar --- 
//        //buttonLogic.UpdatePicturBox(graphics);  //--- Este es el refresh

//        #region Draw All Components
//        internal void DrawComponents(States state)    //--- Global Method ----
//        {
//            DrawGrid();

//            if (ElementsCollection.Polygons.Count() > 0)
//            {
//                foreach (Area area in ElementsCollection.Areas)
//                {
//                    DrawArea(area, state);

//                    if (area.Racks != null)     //---- Omitiremos esta linea por el momento //---- Al parecer no funciona de la forma que se tenia pensando ---
//                    {
//                        foreach (Rackc rack in area.Racks.SkipLast(1))
//                        {
//                            DrawRack(rack, state);
//                        }
//                    }
//                }
//            }


//            //--- Se implementaria para dibujar las lineas y los aristas adicionales --- 

//        }
//        #endregion


//        #region Internal Methods

//        #region DrawGrid
//        internal void DrawGrid()
//        {


//            //----- Puntos a trabajar --
//            /*
//             * Crear Stilo para Grid
//             * Difiniri Interfaz para los estilos 
//             * Definir interfaz para los objetos y poder tener polimorfirmos
//             */

//            Models.Grid grid = new  Models.Grid();
//            string labelX = grid.Style.labelX;
//            string labelY = grid.Style.labelY;
//            Font font = grid.Style.Fontg;
//            Brush brush = grid.Style.Brushg;
//            int cellSmall = grid.Style.CellSmall;
//            int cellMedium = grid.Style.CellMedium;
//            Pen pengrid = grid.Style.Pengrid;
//            Pen pengridM = grid.Style.PengridM;
//            Pen pendlines = grid.Style.Pendlines;

//            for (int x = 0; x <= pictureBox.Width; x += cellSmall)
//            {
//                graphics.DrawLine(pengrid, x, 0, x, pictureBox.Height);
//            }

//            for (int y = 0; y <= pictureBox.Height; y += cellSmall)
//            {
//                graphics.DrawLine(pengrid, 0, y, pictureBox.Width, y);
//            }

//            for (int x = 0; x <= pictureBox.Width; x += cellMedium)
//            {
//                graphics.DrawLine(pengridM, x, 0, x, pictureBox.Height);
//            }

//            for (int y = 0; y <= pictureBox.Height; y += cellMedium)
//            {
//                graphics.DrawLine(pengridM, 0, y, pictureBox.Width, y);
//            }

//            int verticalX = screenSize.Width / 2 - 60;
//            int verticalY = 0;
//            int verticalHeight = pictureBox.Height;
//            graphics.DrawLine(pendlines, verticalX, verticalY, verticalX, verticalHeight);
//            graphics.DrawString(labelY, font, brush, screenSize.Width / 2 - 50, 0);

//            int horizontalX = 0;
//            int horizontalY = screenSize.Height / 2 - 40;
//            int horizontalWidth = pictureBox.Width;
//            graphics.DrawLine(pendlines, horizontalX, horizontalY, horizontalWidth, horizontalY);
//            graphics.DrawString(labelX, font, brush, 0, screenSize.Height / 2 - 60);

//            //--- Preguntar por la condicion de si esta activado el boton ----
//            //--- Agregar condicional if ---

//            //pengrid.Dispose();
//            //pengridM.Dispose();
//            //pendlines.Dispose();
//        }
//        #endregion

//        #region Draw TextBox
//        internal void DrawTextBox(InfoBox textBox, States state)
//        {
//            //---- Update Method --- Inactive for moment ----
//            //PolygonStyle style = textBox.polygonStyle; 
//            //Boolean isVisibleBorder = textBox.ViewStates.VisibleBorder;        //--- Consider el objetc Textbox
//            //Boolean isVisibleText = textBox.ViewStates.VisibleTextFigure;
//            //Brush brus = style.BrushPolygon;
//            //Pen penLine = style.PenLine;
//            //GraphicsPath pathBorder = textBox.GraphcsPath;
//            //Font font = style.FontTextFigure;
//            //Brush brushText = style.BrushTextFigure;    

//            //if (isVisibleBorder)
//            //{
//            //    graphics.DrawPolygon(penLine, pathBorder.PathPoints);
//            //    graphics.FillPolygon(brus, pathBorder.PathPoints);
//            //}

//            //if (isVisibleText)
//            //{

//            //    PointF newLct = textBox.GraphcsPath.GetBounds().Location;

//            //    newLct = new PointF(newLct.X + 10, newLct.Y + 8);

//            //    graphics.DrawString(textBox.Areastrg, font, brushText, newLct); 
//            //    graphics.DrawString(textBox.Widthstrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.Heightstrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.PosXstrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.PosYstrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.Ariststrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.Anglestrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    //--- Update the value of Heigth Box ---
//            //}

//        }
//        #endregion

//        #region Draw Polygon
//        internal void DrawArea(Area area, States state)
//        {
//            //Boolean viewAristBorder = area.StiStylArea.VisibleAristsBorder;       //---
//            Boolean viewAristBorder = area.State.VisibleLinesMessuare;
//            Boolean viewAristSubAreas = area.State.VisibleLinesSubAreas;     //---- Se estaria agregando otra porpiedad de tipo booleano para espeficar que se esta modificando
//            //Polygon polygon = area;    //--- Modification ---
//            DrawPolygon(area, state);

//            if (viewAristBorder)
//            {
//                //List<Aristc> aristsBase = area.AristsBaseLst;
//                //List<Aristc> aristsHztl = area.AristsHrzntlLst;
//                //List<Aristc> aristsVrtcl = area.AristsVrtclLst;
//                //DrawArist(aristsBase);
//                //DrawArist(aristsHztl);
//                //DrawArist(aristsVrtcl);


        

//                List<LengthLine> aristBases = area.LengthLinesMeasures;   //--- Modification ---
//                DrawArist(aristBases);


//                 //--- Repair the logic ----

//                //List<Aristc> aristsBorder = area.AristSubArea;

//                //--- Modify the logic to print 2 list of PointF ---

//                //--- Change stylePen ---- 
//                //foreach(Aristc arst in aristsBorder)
//                //{

//                //}
//                //DrawArist(aristsBorder);
//            }

//            if (viewAristSubAreas)
//            {
//                List<LengthLine> aristSubAreas = area.LinesDefineAreas;
//                DrawArist(aristSubAreas);
//            }


//        }
//        #endregion

//        internal void DrawRack(Rackc rack, States state)
//        {
//            Polygon polygon = rack;
//            DrawPolygon(rack, state);
//        }

//        #region Draw Raw
//        #endregion

//        #region DrawPolygon
//        private void DrawPolygon(Polygon polygn, States state)   //--- En este caso se debe dibujar un Area ---   Determinar el etipo de objeto que se esta recibiendo ---
//        {
//            //---- Update the states values for the new values declarated  ----

//            var element = polygn;

//            if (polygn is Area)
//            {
//                element = (Area)polygn;    
//            }else
//            {
//                element = (Rackc)polygn;
//            }

//            Boolean isVisibleBorder = element.State.VisibleBorder;
//            Boolean isVisibleArist = element.State.VisibleLinesMessuare;  
//            Boolean isVisibleVertex = element.State.VisibleVertexFig;
//            Boolean isVisibleLight = element.State.VisibleLightBorder;
//            Boolean isVisibleText = element.State.VisibleName;
//            Brush brusPolygn = element.Style.BrushPolygon;
//            Pen penlinePolygn = element.Style.PenLine;

//            GraphicsPath pathBorder = element.GraphcsPath;    

//            graphics.FillPolygon(brusPolygn, pathBorder.PathPoints);
//            graphics.DrawPolygon(penlinePolygn, pathBorder.PathPoints);

//            PointF pLocation = toPointF(element.CenterRectangleBorder);    //---- Last Modification ---
//            //PointD pntCtrl = element.CenterRectangleBorder;    
//            //PointF pLocation = new PointF((float)pntCtrl.X, (float)pntCtrl.Y);



//            graphics.DrawString(element.Area.ToString(), new Font("Arial", 8), Brushes.Red, pLocation);
//            state.controlsProperties.TBxArea.Text = element.Area.ToString();


//            //--- Pondremos una caja descriptiva para que vaya impirmiendo los valores al instante ---- 
//            //--- Una solucion es pintar un cuadro en la esquina superior donde mostraremos valores de propiedades para tener un mayor dinamismo ----
//            isVisibleText = false;      //----Estamos reasignando este valor ------ 
//            if (isVisibleText)
//            {
//                string textPolgn = element.Name;
//                Font fontText = element.Style.FontTextFigure;
//                Brush brushText = element.Style.BrushTextFigure;
//                PointD pointPostn = element.CenterRectangleBorder;
//                PointF location = new PointF((float)pointPostn.X, (float)pointPostn.Y);
//                graphics.DrawString(textPolgn, fontText, brushText, location); 
//            }

//            if (isVisibleBorder)
//            {
//                List<Vertex> vertexBorder = element.VertexBorder;

//                DrawBorderRectangle(element);
//                DrawVertexBorder(element);
//            }
//            if (isVisibleArist)
//            {
//                List<LengthLine> Arists = element.LengthLinesMeasures;

//                DrawArist(Arists);
//            }
//            if (isVisibleVertex)
//            {
//                DrawVertexFig(element);
//            }

//            //---Tednra que pintarse a posteriori --- 
//            if (isVisibleLight)
//            {

//            }
//        }
//        #endregion

//        #endregion

//        #region Private Methods

//        #region DrawBorderFig
//        private void DrawBorderRectangle(Polygon polygon)
//        {
//            GraphicsPath pathBorder = polygon.GraphcsPath;
//            RectangleF rectangleBorder = pathBorder.GetBounds();
//            Pen penlinEgde = polygon.Style.PenArisTBorder;
//            penlinEgde.DashStyle = DashStyle.Dash;

//            Brush brushCinfenVert = polygon.Style.BrushCircunfcVertxBord;
//            Brush brushCircleVert = polygon.Style.BrushVertexBorder;
//            Pen penlineRotation = polygon.Style.PenLinePontRotation;

//            PointD[] lr = polygon.LineRotaion;
//            PointF[] lineRotation = new PointF[] 
//            { 
//                new PointF((float)lr[0].X, (float)lr[0].Y), 
//                new PointF((float)lr[1].X, (float)lr[1].Y) 
//            };

//            graphics.DrawRectangle(penlinEgde, rectangleBorder.X, rectangleBorder.Y, rectangleBorder.Width, rectangleBorder.Height);
//            graphics.DrawLine(penlineRotation, lineRotation[0], lineRotation[1]);

//        }
//        #endregion

//        #region DrawVertex Figure
//        private void DrawVertexFig(Polygon polygon)
//        {
//            List<Vertex> vertexs = polygon.VertexFigure;

//            Brush bCircle;
//            Brush bCircunfc;
//            RectangleF rCircle;
//            RectangleF rCircunfenc;

//            foreach(Vertex vertx in vertexs)
//            {
//                bCircle = vertx.Style.brushCircle;
//                bCircunfc = vertx.Style.brushCircunference;
//                rCircle = vertx.Circle;
//                rCircunfenc = vertx.Circunference;
//                //--- Modified ---
//                graphics.DrawRectangle(new Pen(Color.Black), vertx.Border.X, vertx.Border.Y, vertx.Border.Width, vertx.Border.Height);
//                graphics.FillEllipse(bCircunfc, rCircunfenc);
//                graphics.FillEllipse(bCircle, rCircle);
//            }

//        }
//        #endregion

//        #region DrawVertex
//        private void DrawVertexBorder(Polygon polygon)
//        {
//            List<Vertex> vertexs = polygon.VertexBorder;
//            Brush circle = polygon.Style.BrushVertexBorder;
//            Brush Circunference = polygon.Style.BrushCircunfcVertxBord;
            
//            RectangleF rCircle;
//            RectangleF rCicunfe;

//            foreach (Vertex vertex in vertexs)
//            {
//                rCicunfe = vertex.Circunference;
//                rCircle = vertex.Circle;
//                graphics.FillEllipse(Circunference, rCicunfe);
//                graphics.FillEllipse(circle, rCircle);
//            }
//        }
//        #endregion

//        #region Draw Arists
//        private void DrawArist(List<LengthLine> LengthLines)
//        {
//            Pen penLine;
//            Brush brusTriangl;
//            PointD startP;
//            PointD endP;
//            Arrowhead firtsArrow;
//            Arrowhead secondArrow;
//            string sizeString;
//            Font fontText;
//            Brush brushText;
//            int offHeight = 0;
//            PointD locationText;

//            Boolean isvisibleTraingle;
//            Boolean isVisiblePillars;
//            Boolean isVisibleName;
//            Boolean isDelimiter;
//            Boolean isVisibleLength;

//            foreach(LengthLine lengthLine in LengthLines)
//            {
//                penLine = lengthLine.Style.PenLine;
//                startP =  lengthLine.StartPoint;
//                endP = lengthLine.EndPoint;

//                PointF startF = new PointF((float)startP.X, (float)startP.Y);       //---- Modification
//                PointF endF = new PointF((float)endP.X, (float)endP.Y);             //---- Modification
                
//                brusTriangl = lengthLine.Style.brushTriangleArist;
//                firtsArrow = lengthLine.ArrowheadFirst;       
//                secondArrow = lengthLine.ArrowheadSecond;     
//                sizeString = Math.Round( lengthLine.Lenght).ToString();             //---- Modificacion en la impresion del valor ---
//                fontText = lengthLine.Style.FontText;
//                brushText = lengthLine.Style.BrushText;
//                offHeight = fontText.Height / 2;
//                locationText = new PointD(lengthLine.PointCenter.X, lengthLine.PointCenter.Y - offHeight); 

//                isDelimiter = lengthLine.State.Delimiter;     
//                isVisiblePillars = lengthLine.State.VisiblePillars; 
//                isvisibleTraingle = lengthLine.State.VisibleTriangles;  
//                isVisibleName = lengthLine.State.VisibleName;     
//                isVisibleLength = lengthLine.State.VisibleLength;   

//                if (lengthLine.State.VisibleLightLine) 
//                {
//                    Pen penLight = lengthLine.Style.PenLightLine;
//                    graphics.DrawLine(penLight, startF, endF);     //---- Modification 
//                }

//                if (isDelimiter) 
//                {
//                    lengthLine.Style.ColorLine = Color.Black;
//                    penLine = new Pen(lengthLine.Style.ColorLine, 1.5f);
//                    penLine.DashStyle = DashStyle.Dash;

//                }

//                graphics.DrawLine(penLine, startF, endF);        //--- Modification  

//                if (isVisiblePillars)
//                {
//                    graphics.DrawLine(penLine, toPointF( lengthLine.PillarStart.StartPoint), toPointF( lengthLine.PillarStart.EndPoint));
//                    graphics.DrawLine(penLine, toPointF( lengthLine.PillarEnd.StartPoint),toPointF( lengthLine.PillarEnd.EndPoint));
//                }

//                if (isvisibleTraingle)
//                {
//                    graphics.FillPolygon(brusTriangl, toPointF(firtsArrow.Points.ToArray()));
//                    graphics.FillPolygon(brusTriangl, toPointF(secondArrow.Points.ToArray()));
//                }

//                if (isVisibleName)    //---- Review inactive ----
//                {
//                    graphics.DrawString(sizeString, fontText, brushText, toPointF( locationText));
//                }

//                if (isVisibleLength)
//                {
//                    graphics.DrawString(sizeString, fontText, brushText, toPointF( locationText));
//                }


//            }
//        }
//        #endregion



//        #region PointD to PointF
//        private PointF toPointF(PointD point)
//        {
//            return new PointF((float)point.X, (float)point.Y);
//        }

//        private PointF toPointF(Point point)
//        {
//            return new PointF(point.X, point.Y);
//        }

//        private PointF[] toPointF (PointD[] points)    //-- Verif Process 
//        {
//            List<PointF> result = new List<PointF>();
            
//            foreach (PointD point in points)
//            {
//                result.Add(new PointF((float)point.X, (float)point.Y));
//            }

//            return result.ToArray();
//        }

//        #endregion

//        #region PointF to PointD
//        private PointD toPointD(PointF point)
//        {
//            return new PointD(point.X, point.Y);
//        }

//        private PointD toPointD(Point point)
//        {
//            return new PointD(point.X, point.Y);
//        }

//        #endregion

//        #region DrawLight
//        private void DrawLightBorder()
//        {

//        }
//        #endregion

//        #endregion
//    }
//}




//namespace CadDesigner.LogicalService
//{
//    internal class PaintCls
//    {
//        #region Fields
//        private Graphics graphics;
//        private PictureBox pictureBox;
//        private static Rectangle screenSize = Screen.PrimaryScreen.Bounds;
//        #endregion

//        #region Constructor
//        public PaintCls(Graphics graphics, PictureBox picturBox)
//        {
//            graphics.SmoothingMode = SmoothingMode.AntiAlias;
//            graphics.TextRenderingHint = TextRenderingHint.AntiAlias;
//            this.pictureBox = picturBox;
//            this.graphics = graphics;
//        }
//        #endregion

//        //--- Estos metodos podrian ser estaticos -----
//        //--- Revisar el tema de graphis, como mencionamos esta calse solo debe pintar --- 
//        //buttonLogic.UpdatePicturBox(graphics);  //--- Este es el refresh

//        #region Draw All Components
//        internal void DrawComponents(States state)    //--- Global Method ----
//        {
//            DrawGrid();

//            if (ElementsCollection.Polygons.Count() > 0)
//            {
//                foreach (Area area in ElementsCollection.Areas)
//                {
//                    DrawArea(area, state);

//                    if (area.Racks != null)     //---- Omitiremos esta linea por el momento //---- Al parecer no funciona de la forma que se tenia pensando ---
//                    {
//                        foreach (Rackc rack in area.Racks.SkipLast(1))
//                        {
//                            DrawRack(rack, state);
//                        }
//                    }
//                }
//            }


//            //--- Se implementaria para dibujar las lineas y los aristas adicionales --- 

//        }
//        #endregion


//        #region Internal Methods

//        #region DrawGrid
//        internal void DrawGrid()
//        {


//            //----- Puntos a trabajar --
//            /*
//             * Crear Stilo para Grid
//             * Difiniri Interfaz para los estilos 
//             * Definir interfaz para los objetos y poder tener polimorfirmos
//             */

//            Models.Grid grid = new  Models.Grid();
//            string labelX = grid.Style.labelX;
//            string labelY = grid.Style.labelY;
//            Font font = grid.Style.Fontg;
//            Brush brush = grid.Style.Brushg;
//            int cellSmall = grid.Style.CellSmall;
//            int cellMedium = grid.Style.CellMedium;
//            Pen pengrid = grid.Style.Pengrid;
//            Pen pengridM = grid.Style.PengridM;
//            Pen pendlines = grid.Style.Pendlines;

//            for (int x = 0; x <= pictureBox.Width; x += cellSmall)
//            {
//                graphics.DrawLine(pengrid, x, 0, x, pictureBox.Height);
//            }

//            for (int y = 0; y <= pictureBox.Height; y += cellSmall)
//            {
//                graphics.DrawLine(pengrid, 0, y, pictureBox.Width, y);
//            }

//            for (int x = 0; x <= pictureBox.Width; x += cellMedium)
//            {
//                graphics.DrawLine(pengridM, x, 0, x, pictureBox.Height);
//            }

//            for (int y = 0; y <= pictureBox.Height; y += cellMedium)
//            {
//                graphics.DrawLine(pengridM, 0, y, pictureBox.Width, y);
//            }

//            int verticalX = screenSize.Width / 2 - 60;
//            int verticalY = 0;
//            int verticalHeight = pictureBox.Height;
//            graphics.DrawLine(pendlines, verticalX, verticalY, verticalX, verticalHeight);
//            graphics.DrawString(labelY, font, brush, screenSize.Width / 2 - 50, 0);

//            int horizontalX = 0;
//            int horizontalY = screenSize.Height / 2 - 40;
//            int horizontalWidth = pictureBox.Width;
//            graphics.DrawLine(pendlines, horizontalX, horizontalY, horizontalWidth, horizontalY);
//            graphics.DrawString(labelX, font, brush, 0, screenSize.Height / 2 - 60);

//            //--- Preguntar por la condicion de si esta activado el boton ----
//            //--- Agregar condicional if ---

//            //pengrid.Dispose();
//            //pengridM.Dispose();
//            //pendlines.Dispose();
//        }
//        #endregion

//        #region Draw TextBox
//        internal void DrawTextBox(InfoBox textBox, States state)
//        {
//            //---- Update Method --- Inactive for moment ----
//            //PolygonStyle style = textBox.polygonStyle; 
//            //Boolean isVisibleBorder = textBox.ViewStates.VisibleBorder;        //--- Consider el objetc Textbox
//            //Boolean isVisibleText = textBox.ViewStates.VisibleTextFigure;
//            //Brush brus = style.BrushPolygon;
//            //Pen penLine = style.PenLine;
//            //GraphicsPath pathBorder = textBox.GraphcsPath;
//            //Font font = style.FontTextFigure;
//            //Brush brushText = style.BrushTextFigure;    

//            //if (isVisibleBorder)
//            //{
//            //    graphics.DrawPolygon(penLine, pathBorder.PathPoints);
//            //    graphics.FillPolygon(brus, pathBorder.PathPoints);
//            //}

//            //if (isVisibleText)
//            //{

//            //    PointF newLct = textBox.GraphcsPath.GetBounds().Location;

//            //    newLct = new PointF(newLct.X + 10, newLct.Y + 8);

//            //    graphics.DrawString(textBox.Areastrg, font, brushText, newLct); 
//            //    graphics.DrawString(textBox.Widthstrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.Heightstrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.PosXstrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.PosYstrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.Ariststrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    graphics.DrawString(textBox.Anglestrg, font, brushText, new PointF(newLct.X, newLct.Y + 12));
//            //    //--- Update the value of Heigth Box ---
//            //}

//        }
//        #endregion

//        #region Draw Polygon
//        internal void DrawArea(Area area, States state)
//        {
//            //Boolean viewAristBorder = area.StiStylArea.VisibleAristsBorder;       //---
//            Boolean viewAristBorder = area.State.VisibleLinesMessuare;
//            Boolean viewAristSubAreas = area.State.VisibleLinesSubAreas;     //---- Se estaria agregando otra porpiedad de tipo booleano para espeficar que se esta modificando
//            //Polygon polygon = area;    //--- Modification ---
//            DrawPolygon(area, state);

//            if (viewAristBorder)
//            {
//                //List<Aristc> aristsBase = area.AristsBaseLst;
//                //List<Aristc> aristsHztl = area.AristsHrzntlLst;
//                //List<Aristc> aristsVrtcl = area.AristsVrtclLst;
//                //DrawArist(aristsBase);
//                //DrawArist(aristsHztl);
//                //DrawArist(aristsVrtcl);


        

//                List<LengthLine> aristBases = area.LengthLinesMeasures;   //--- Modification ---
//                DrawArist(aristBases);


//                 //--- Repair the logic ----

//                //List<Aristc> aristsBorder = area.AristSubArea;

//                //--- Modify the logic to print 2 list of PointF ---

//                //--- Change stylePen ---- 
//                //foreach(Aristc arst in aristsBorder)
//                //{

//                //}
//                //DrawArist(aristsBorder);
//            }

//            if (viewAristSubAreas)
//            {
//                List<LengthLine> aristSubAreas = area.LinesDefineAreas;
//                DrawArist(aristSubAreas);
//            }


//        }
//        #endregion

//        internal void DrawRack(Rackc rack, States state)
//        {
//            Polygon polygon = rack;
//            DrawPolygon(rack, state);
//        }

//        #region Draw Raw
//        #endregion

//        #region DrawPolygon
//        private void DrawPolygon(Polygon polygn, States state)   //--- En este caso se debe dibujar un Area ---   Determinar el etipo de objeto que se esta recibiendo ---
//        {
//            //---- Update the states values for the new values declarated  ----

//            var element = polygn;

//            if (polygn is Area)
//            {
//                element = (Area)polygn;    
//            }else
//            {
//                element = (Rackc)polygn;
//            }

//            Boolean isVisibleBorder = element.State.VisibleBorder;
//            Boolean isVisibleArist = element.State.VisibleLinesMessuare;  
//            Boolean isVisibleVertex = element.State.VisibleVertexFig;
//            Boolean isVisibleLight = element.State.VisibleLightBorder;
//            Boolean isVisibleText = element.State.VisibleName;
//            Brush brusPolygn = element.Style.BrushPolygon;
//            Pen penlinePolygn = element.Style.PenLine;

//            GraphicsPath pathBorder = element.GraphcsPath;    

//            graphics.FillPolygon(brusPolygn, pathBorder.PathPoints);
//            graphics.DrawPolygon(penlinePolygn, pathBorder.PathPoints);

//            PointF pLocation = toPointF(element.CenterRectangleBorder);    //---- Last Modification ---
//            //PointD pntCtrl = element.CenterRectangleBorder;    
//            //PointF pLocation = new PointF((float)pntCtrl.X, (float)pntCtrl.Y);



//            graphics.DrawString(element.Area.ToString(), new Font("Arial", 8), Brushes.Red, pLocation);
//            state.controlsProperties.TBxArea.Text = element.Area.ToString();


//            //--- Pondremos una caja descriptiva para que vaya impirmiendo los valores al instante ---- 
//            //--- Una solucion es pintar un cuadro en la esquina superior donde mostraremos valores de propiedades para tener un mayor dinamismo ----
//            isVisibleText = false;      //----Estamos reasignando este valor ------ 
//            if (isVisibleText)
//            {
//                string textPolgn = element.Name;
//                Font fontText = element.Style.FontTextFigure;
//                Brush brushText = element.Style.BrushTextFigure;
//                PointD pointPostn = element.CenterRectangleBorder;
//                PointF location = new PointF((float)pointPostn.X, (float)pointPostn.Y);
//                graphics.DrawString(textPolgn, fontText, brushText, location); 
//            }

//            if (isVisibleBorder)
//            {
//                List<Vertex> vertexBorder = element.VertexBorder;

//                DrawBorderRectangle(element);
//                DrawVertexBorder(element);
//            }
//            if (isVisibleArist)
//            {
//                List<LengthLine> Arists = element.LengthLinesMeasures;

//                DrawArist(Arists);
//            }
//            if (isVisibleVertex)
//            {
//                DrawVertexFig(element);
//            }

//            //---Tednra que pintarse a posteriori --- 
//            if (isVisibleLight)
//            {

//            }
//        }
//        #endregion

//        #endregion

//        #region Private Methods

//        #region DrawBorderFig
//        private void DrawBorderRectangle(Polygon polygon)
//        {
//            GraphicsPath pathBorder = polygon.GraphcsPath;
//            RectangleF rectangleBorder = pathBorder.GetBounds();
//            Pen penlinEgde = polygon.Style.PenArisTBorder;
//            penlinEgde.DashStyle = DashStyle.Dash;

//            Brush brushCinfenVert = polygon.Style.BrushCircunfcVertxBord;
//            Brush brushCircleVert = polygon.Style.BrushVertexBorder;
//            Pen penlineRotation = polygon.Style.PenLinePontRotation;

//            PointD[] lr = polygon.LineRotaion;
//            PointF[] lineRotation = new PointF[] 
//            { 
//                new PointF((float)lr[0].X, (float)lr[0].Y), 
//                new PointF((float)lr[1].X, (float)lr[1].Y) 
//            };

//            graphics.DrawRectangle(penlinEgde, rectangleBorder.X, rectangleBorder.Y, rectangleBorder.Width, rectangleBorder.Height);
//            graphics.DrawLine(penlineRotation, lineRotation[0], lineRotation[1]);

//        }
//        #endregion

//        #region DrawVertex Figure
//        private void DrawVertexFig(Polygon polygon)
//        {
//            List<Vertex> vertexs = polygon.VertexFigure;

//            Brush bCircle;
//            Brush bCircunfc;
//            RectangleF rCircle;
//            RectangleF rCircunfenc;

//            foreach(Vertex vertx in vertexs)
//            {
//                bCircle = vertx.Style.brushCircle;
//                bCircunfc = vertx.Style.brushCircunference;
//                rCircle = vertx.Circle;
//                rCircunfenc = vertx.Circunference;
//                //--- Modified ---
//                graphics.DrawRectangle(new Pen(Color.Black), vertx.Border.X, vertx.Border.Y, vertx.Border.Width, vertx.Border.Height);
//                graphics.FillEllipse(bCircunfc, rCircunfenc);
//                graphics.FillEllipse(bCircle, rCircle);
//            }

//        }
//        #endregion

//        #region DrawVertex
//        private void DrawVertexBorder(Polygon polygon)
//        {
//            List<Vertex> vertexs = polygon.VertexBorder;
//            Brush circle = polygon.Style.BrushVertexBorder;
//            Brush Circunference = polygon.Style.BrushCircunfcVertxBord;
            
//            RectangleF rCircle;
//            RectangleF rCicunfe;

//            foreach (Vertex vertex in vertexs)
//            {
//                rCicunfe = vertex.Circunference;
//                rCircle = vertex.Circle;
//                graphics.FillEllipse(Circunference, rCicunfe);
//                graphics.FillEllipse(circle, rCircle);
//            }
//        }
//        #endregion

//        #region Draw Arists
//        private void DrawArist(List<LengthLine> LengthLines)
//        {
//            Pen penLine;
//            Brush brusTriangl;
//            PointD startP;
//            PointD endP;
//            Arrowhead firtsArrow;
//            Arrowhead secondArrow;
//            string sizeString;
//            Font fontText;
//            Brush brushText;
//            int offHeight = 0;
//            PointD locationText;

//            Boolean isvisibleTraingle;
//            Boolean isVisiblePillars;
//            Boolean isVisibleName;
//            Boolean isDelimiter;
//            Boolean isVisibleLength;

//            foreach(LengthLine lengthLine in LengthLines)
//            {
//                penLine = lengthLine.Style.PenLine;
//                startP =  lengthLine.StartPoint;
//                endP = lengthLine.EndPoint;

//                PointF startF = new PointF((float)startP.X, (float)startP.Y);       //---- Modification
//                PointF endF = new PointF((float)endP.X, (float)endP.Y);             //---- Modification
                
//                brusTriangl = lengthLine.Style.brushTriangleArist;
//                firtsArrow = lengthLine.ArrowheadFirst;       
//                secondArrow = lengthLine.ArrowheadSecond;     
//                sizeString = Math.Round( lengthLine.Lenght).ToString();             //---- Modificacion en la impresion del valor ---
//                fontText = lengthLine.Style.FontText;
//                brushText = lengthLine.Style.BrushText;
//                offHeight = fontText.Height / 2;
//                locationText = new PointD(lengthLine.PointCenter.X, lengthLine.PointCenter.Y - offHeight); 

//                isDelimiter = lengthLine.State.Delimiter;     
//                isVisiblePillars = lengthLine.State.VisiblePillars; 
//                isvisibleTraingle = lengthLine.State.VisibleTriangles;  
//                isVisibleName = lengthLine.State.VisibleName;     
//                isVisibleLength = lengthLine.State.VisibleLength;   

//                if (lengthLine.State.VisibleLightLine) 
//                {
//                    Pen penLight = lengthLine.Style.PenLightLine;
//                    graphics.DrawLine(penLight, startF, endF);     //---- Modification 
//                }

//                if (isDelimiter) 
//                {
//                    lengthLine.Style.ColorLine = Color.Black;
//                    penLine = new Pen(lengthLine.Style.ColorLine, 1.5f);
//                    penLine.DashStyle = DashStyle.Dash;

//                }

//                graphics.DrawLine(penLine, startF, endF);        //--- Modification  

//                if (isVisiblePillars)
//                {
//                    graphics.DrawLine(penLine, toPointF( lengthLine.PillarStart.StartPoint), toPointF( lengthLine.PillarStart.EndPoint));
//                    graphics.DrawLine(penLine, toPointF( lengthLine.PillarEnd.StartPoint),toPointF( lengthLine.PillarEnd.EndPoint));
//                }

//                if (isvisibleTraingle)
//                {
//                    graphics.FillPolygon(brusTriangl, toPointF(firtsArrow.Points.ToArray()));
//                    graphics.FillPolygon(brusTriangl, toPointF(secondArrow.Points.ToArray()));
//                }

//                if (isVisibleName)    //---- Review inactive ----
//                {
//                    graphics.DrawString(sizeString, fontText, brushText, toPointF( locationText));
//                }

//                if (isVisibleLength)
//                {
//                    graphics.DrawString(sizeString, fontText, brushText, toPointF( locationText));
//                }


//            }
//        }
//        #endregion



//        #region PointD to PointF
//        private PointF toPointF(PointD point)
//        {
//            return new PointF((float)point.X, (float)point.Y);
//        }

//        private PointF toPointF(Point point)
//        {
//            return new PointF(point.X, point.Y);
//        }

//        private PointF[] toPointF (PointD[] points)    //-- Verif Process 
//        {
//            List<PointF> result = new List<PointF>();
            
//            foreach (PointD point in points)
//            {
//                result.Add(new PointF((float)point.X, (float)point.Y));
//            }

//            return result.ToArray();
//        }

//        #endregion

//        #region PointF to PointD
//        private PointD toPointD(PointF point)
//        {
//            return new PointD(point.X, point.Y);
//        }

//        private PointD toPointD(Point point)
//        {
//            return new PointD(point.X, point.Y);
//        }

//        #endregion

//        #region DrawLight
//        private void DrawLightBorder()
//        {

//        }
//        #endregion

//        #endregion
//    }
//}




//namespace CadDesigner.ModelsObject
//{
//    internal class Area : Polygon
//    {
//        #region Fields
//        private int subcount = 0;
//        private AreaState _stateArea = new AreaState();
//        private AreaStyle _styleArea = new AreaStyle();
//        #endregion

//        #region Properties
//        public Boolean LockProperties { get; set; } = false;
//        public List<Rackc> Racks { get; set; }
//        public List<SubAreac> SubAreasc { get; set; } = new List<SubAreac>();
//        public List<LengthLine> LinesDefineAreas { get; set; } = new List<LengthLine>();    //----- Lines to define SubAreas --- (Implemetation Current )
//        public List<LengthLine> LinesDefaultToDefine { get; set; } = new List<LengthLine>();    //--- New  implementation (Inactive )  Using 
//        public override AreaState State { get { return _stateArea; } }
//        public override AreaStyle Style { get { return _styleArea; } }
//        #endregion

//        #region Constructor
//        public Area(List<PointD> pointsArea, int Id) : base(pointsArea, Id)
//        {
//            this._stateArea = new AreaState();
//            this._styleArea = new AreaStyle();
//            this.ContxtMenuStrpPolygon.Items.Add("Add Vertex");
//            CreateAristFundamentalBorder();
//        }
//        #endregion

//        #region Internal Methods

//        #region AddVertex
//        internal void AddVertex(PointD clicPoint)
//        {
//            int next = 0;
//            List<PointD> listPointstemp = new List<PointD>();

//            if (this.Points.Count < 2)
//            {
//                return;
//            }

//            for (int i = 0; i <= this.Points.Count - 1; i++)      //--- Para no hacer esto podrias agregar al polygon sus aristas --- // y recorrer cada arista? 
//            {

//                PointD startPoint = this.Points[i];
//                if (i == this.Points.Count - 1)
//                {
//                    next = 0;
//                }
//                else
//                {
//                    next = i + 1;
//                }
//                PointD endPoint = this.Points[next];

//                listPointstemp.Add(startPoint);

//                Boolean ExistPoint = Measures.DeterminePointArist(startPoint, endPoint, clicPoint, 3);   //---- Moficicar ya con el metodo agregado en la clase Straight ---
//                if (ExistPoint)
//                {
//                    listPointstemp.Add(clicPoint);
//                }
//            }

//            this.Points = listPointstemp;
//            Rebuild();
//        }
//        #endregion

//        #region Remove Vertex
//        internal void RemoveVertex(Vertex vertexd)    //--- Modification -----
//        {
//            if (vertexd.Id != -1)
//            {
//                List<PointD> points = this.Points;
//                if (points.Count() > 3)
//                {
//                    points.Remove(vertexd.Point);
//                    this.Points = points;
//                    Rebuild();
//                }
//            }
//        }
//        #endregion

//        #region Add Arist Reference
//        internal void AddLineReference()
//        {

//        }
//        #endregion

//        #region Define SubArea
//        internal void DefineSubArea(PointF mouseLocation)
//        {
//            subcount++;
//            string nameId = $"SubArea" + subcount;
//            SubAreasc.Add(new SubAreac(Points, subcount));
//        }
//        #endregion


//        #region Update Area
//        internal void UpdateArea()
//        {
//            UpdatePolygon();
//            UpdateLinesDefineAreas();     //--- Esta parte debe ir embebida dentro del Update Polygon ---
//            //---- Actualizar los aristas fundamentales del area --- 
//        }
//        #endregion

//        #region AddArist
//        internal void AddAristFigure()
//        {
//            //--- Update Values ---
//            //--- Agregar o queitar Aristas al border de la figura --
//        }
//        #endregion

//        #endregion


//        #region Private Methods

//        #region Create Arist
//        private void CreateArist(PointF startPoint, PointF endPoint)
//        {

//        }
//        #endregion

//        #region Update Arist
//        private void UpdateLinesDefineAreas()    //--- Update Lines Default to modifie SubAreas ------ 
//        {
//            PointD pLeftTop = this.VertxRectangleBordr[0];
//            PointD pRigthTop = this.VertxRectangleBordr[1];
//            PointD pRightButtm = this.VertxRectangleBordr[2];
//            PointD pLeftButtm = this.VertxRectangleBordr[3];     //--- Inactive ---- 

//            List<LengthLine> arisrtBorder = this.LinesDefineAreas;      //----- Modification  -----

//            foreach (LengthLine lengthLine in arisrtBorder)
//            {
//                if (Math.Abs(lengthLine.Id) % 2 == 0)
//                {
//                    lengthLine.StartPoint = pLeftTop;
//                    lengthLine.EndPoint = pRigthTop;
//                }
//                else
//                {
//                    lengthLine.StartPoint = pRigthTop;
//                    lengthLine.EndPoint = pRightButtm;
//                }
//                lengthLine.UpdateLengthLine();                     //------ Modification
//            }
//        }
//        #endregion

//        #region Create Arist Border
//        private void CreateAristFundamentalBorder()               //------ Creata Lines to define SubAreas ---
//        {
//            List<LengthLine> listLengthSubareas = new List<LengthLine>();


//            //--- Los puntos los trataremos dentro de un array ----

//            PointD pLeftTop = this.VertxRectangleBordr[0];
//            PointD pRigthTop = this.VertxRectangleBordr[1];
//            PointD pRightButtm = this.VertxRectangleBordr[2];
//            PointD pLeftButtm = this.VertxRectangleBordr[3];
//            //--- Estas estarna por defecto en el border --- Estas lineas siempre estarian presente en el Area ----



//            //--- Implementation se tendria que implementar el patron de diseno  factory ---  

//            LengthLine lineTop = new LengthLine(-1, pLeftTop, pRigthTop);
//            LengthLine lineRight = new LengthLine(-2, pRigthTop, pRightButtm);
//            LengthLine lineButtom = new LengthLine(-3, pRightButtm, pLeftButtm);
//            LengthLine lineLeft = new LengthLine(-4, pLeftButtm, pLeftTop);


//            //--- Implement Method
//            #region Code (Inactive)  
//            this.LinesDefaultToDefine.Add(lineTop); 
//            this.LinesDefaultToDefine.Add(lineRight);
//            this.LinesDefaultToDefine.Add(lineButtom);
//            this.LinesDefaultToDefine.Add(lineLeft);
           
//            #endregion

//            //--- Primeras lineas moviles que subdiviran las primeras areas --- Antes de estos revisar el comportameinto cuando rotamos la figura ---

//            LengthLine aristBsHrztl = new LengthLine(-2, pLeftTop, pRigthTop, -this.HieghtRglBorder / 2);
//            LengthLine aristBsVrtcl = new LengthLine(-1, pLeftTop, pLeftButtm, -this.WidhReglBorder / 2);
//            LengthLine aristHztl = new LengthLine(0, pLeftTop, pRigthTop);
//            LengthLine aristVtcl = new LengthLine(1, pRigthTop, pRightButtm);

//            listLengthSubareas.Add(aristBsHrztl);
//            listLengthSubareas.Add(aristBsVrtcl);
//            listLengthSubareas.Add(aristHztl);
//            listLengthSubareas.Add(aristVtcl);

//            foreach (LengthLine arist in listLengthSubareas)  //--- Lines SubAreas --- 
//            {
//                arist.State.Delimiter = true;
//                arist.State.VisibleName = false;
//                arist.State.VisibleTriangles = false;
//                arist.State.VisiblePillars = false;
//                arist.State.VisibleLength = false;
//            }

//            this.LinesDefineAreas = listLengthSubareas;

//        }
//        #endregion


//        #region Create LinesDiv
//        private List<LengthLine> CreateLinesDiv(List<PointD> points)      //--- Que se le inytecte el Points Vertex Border, Tener encenta que esta solo es aplicable la primera vez que se realiza la instancia ---
//        {
//            PointD pLeftTop = this.VertxRectangleBordr[0];
//            PointD pRigthTop = this.VertxRectangleBordr[1];
//            PointD pRightButtm = this.VertxRectangleBordr[2];
//            PointD pLeftButtm = this.VertxRectangleBordr[3];

//            return new List<LengthLine>();

//        }
//        #endregion

//        #region Create Lines Sub Areas
//        private void CreateLinesSubAreas(List<PointD> points)    //---> Los puntos que se inyectan en este metodo seran los de los vertices del border rectangle ---
//        {
//            PointD pLeftTop = this.VertxRectangleBordr[0];
//            PointD pRightTop = this.VertxRectangleBordr[1];
//            PointD pRightButtom = this.VertxRectangleBordr[2];
//            PointD pLeftButtom = this.VertxRectangleBordr[3];

//            //---> Inicialmente y por defecto se construiran 6 lineas, recordar que las lineas que estaran sobre los aritas, no se moveran solo estaran creando clones 



//        }
//        #endregion

//        #endregion


//        #region Internal Class

//        #region StateStyle
//        internal class StateStyleArea
//        {
//            public Boolean VisibleAristsBorder { get; set; } = false;

//        }
//        #endregion

//        internal class StateArea
//        {
//            public Boolean LockLocation { get; set; } = false;
//            public Boolean LockForm { get; set; } = false;
//            public Boolean ModifyProperties { get; set; } = false;

//        }

//        #endregion

//    }
//}




    //internal class Arist :  Straight    //---- Posiblemente LengthLine este heredando de esta clse --->
    //{
    //    #region Fields
    //    private ContextMenuStrip _contecMenuStrip;
    //    #endregion

    //    #region Properties
    //    public double Space { get; set; }
    //    public double Angle { get; set; }
    //    public ContextMenuStrip MenuStrip { get { return this._contecMenuStrip; } set { this._contecMenuStrip = value; } }

    //    #endregion


    //    #region Constructor
    //    public Arist(int id, PointD startPoint, PointD endPoint) : base (id, startPoint, endPoint)
    //    {
    //        this._contecMenuStrip = new ContextMenuStrip(); 
    //    }
    //    #endregion

    //    #region Public Metthods
    //    #endregion

    //    #region Internal Methods
    //    #endregion

    //    #region Private Methods
    //    #endregion

    //}




    //namespace CadDesigner.ModelsObject
//{
//    internal class LengthLine : Straight
//    {
//        #region Fields
//        private Arrowhead _arrowheadFirst;
//        private Arrowhead _arrowheadSecond;
//        private Straight _pillarStart;
//        private Straight _pillarEnd;
//        private int _counter = 0;      //--- Este counter esta de mas, revisar bien la implementacion --
//        #endregion

//        #region Properties
//        public double Space { get; set; }
//        public double Angle { get; set; }
//        public Arrowhead ArrowheadFirst { get { return this._arrowheadFirst; } set { } }
//        public Arrowhead ArrowheadSecond { get { return this._arrowheadSecond; } set { } }
//        public ContextMenuStrip ContextMenu { get; set; } = new ContextMenuStrip();
//        public override LengthLineState State { get; }
//        public override LengthLineStyle Style { get; }
//        public Straight PillarStart { get { return this._pillarStart; } set { } }
//        public Straight PillarEnd { get { return this._pillarEnd; } set { } }
//        #endregion

//        #region Constructor
//        internal LengthLine(int id, PointD startPoint, PointD endPoint, double space = 0) : base(id, startPoint, endPoint)
//        {
//            this.Id = id;
//            this.Name = $"LengthLine{id}";
//            this.Space = space;
//            this.Style = new LengthLineStyle();
//            this.State = new LengthLineState();
//            this._pillarStart = new Straight(-1, new PointD(), new PointD());
//            this._pillarEnd = new Straight(-1, new PointD(), new PointD());
//            this.Angle = CalculateAngle(startPoint, endPoint);
//            double angle = this.Angle;
//            DisplacementWihtSpace(startPoint, endPoint, space, angle);
//            this._arrowheadFirst = BuildArrowhead(this.StartPoint, angle);
//            this._arrowheadSecond = BuildArrowhead(this.EndPoint, angle + Math.PI);  //--- Review this implmentation, puede que este causando el pixeleo de lineas al rotar la forma
//        }
//        #endregion

//        #region Methods

//        #region Internal Methods
//        #region UpdateLengthLine
//        internal void UpdateLengthLine()
//        {
//            PointD startPnt = this.StartPoint;
//            PointD endPnt = this.EndPoint;
//            UpdateStraight();
//            this.Angle = CalculateAngle(this.StartPoint, this.EndPoint);        //--- Tomamos los nuevos valores que en teroia ya deben estar actualizados ---
//            double space = this.Space;
//            double angle = this.Angle;
//            DisplacementWihtSpace(startPnt, endPnt, space, angle);
//            this._arrowheadFirst.Head = this.StartPoint;
//            this._arrowheadFirst.Angle = angle;
//            this._arrowheadSecond.Head = this.EndPoint;
//            this._arrowheadSecond.Angle = angle + MathF.PI;
//            this._arrowheadFirst.UpdateArrowhead();
//            this._arrowheadSecond.UpdateArrowhead();
//        }
//        #endregion

//        #endregion

//        #region Private Methods

//        #region Build Arrowhead
//        private Arrowhead BuildArrowhead(PointD headArrow, double angle)   
//        {
//            this._counter++;
//            Arrowhead arrowhead = new Arrowhead(this._counter, headArrow, angle);
//            return arrowhead;
//        }

//        private Arrowhead BuildFisrtArrow(PointF pointHead) 
//        {
//            return new Arrowhead(-1, new PointD(), 0);
//        }

//        #endregion

//        #region Displacement
//        private void DisplacementWihtSpace(PointD start, PointD end, double space, double angle)
//        {
//            double DeltaX = space * Math.Sin(angle);
//            double DeltaY = space * Math.Cos(angle);
//            PointD newStart = new PointD(start.X + DeltaX, start.Y - DeltaY);
//            PointD newEnd = new PointD(end.X + DeltaX, end.Y - DeltaY);
//            this._pillarStart = new Straight(0, this.StartPoint, newStart); 
//            this._pillarEnd = new Straight(1, this.EndPoint, newEnd);
//            this.StartPoint = newStart;
//            this.EndPoint = newEnd;
//            UpdateStraight();
//        }
//        #endregion

//        #region Calculate Angle
//        private double CalculateAngle(PointD start, PointD end)
//        {
//            double angle = Math.Atan2(end.Y - start.Y, end.X - start.X);
//            return angle;
//        }
//        #endregion

//        #endregion

//        #endregion
//    }
//}
