TOTVS Labs - Data Challenge


****1. Parse and extract the data.****


I downloaded zip and extracted: Sample.txt

I converted Json to CSV via https://konklone.io/json/

Output file: TotVSLabs1.csv



**2. Identify a pattern on any set of fields that can help predict how much a customer will spend.**

“complemento/valorTotal” would be the variable to predict.
I extracted data with a SQL query to keep and create variables that can be used in the prediction.

I would do a regression model with:

dependant variable: valorTotal

independant variables: DataDay, ProductNumber, Client



DEFINE TABLE TotVsLabs "csv: /PathToFile/TotVSLabs1.csv";
SELECT
	Complemento_ValorTotal AS TotalValue,
	DAYOFYEAR(ide_dhEmi__date) AS DateDay,
   	CASE WHEN dets_0_prod_xProd IS NOT NULL THEN 1 ELSE 0 END + 
         		CASE WHEN dets_1_prod_xProd IS NOT NULL THEN 1 ELSE 0 END + 
        		CASE WHEN dets_2_prod_xProd IS NOT NULL THEN 1 ELSE 0 END + 
         		CASE WHEN dets_3_prod_xProd IS NOT NULL THEN 1 ELSE 0 END +
         		CASE WHEN dets_4_prod_xProd IS NOT NULL THEN 1 ELSE 0 END + 
         		CASE WHEN dets_5_prod_xProd IS NOT NULL THEN 1 ELSE 0 END + 
         		CASE WHEN dets_6_prod_xProd IS NOT NULL THEN 1 ELSE 0 END +
         		CASE WHEN dets_7_prod_xProd IS NOT NULL THEN 1 ELSE 0 END + 
         		CASE WHEN dets_8_prod_xProd IS NOT NULL THEN 1 ELSE 0 END + 
         		CASE WHEN dets_9_prod_xProd IS NOT NULL THEN 1 ELSE 0 END AS ProductNumber,
    	dets_0_prod_qCom AS Quantity0,
	dets_0_prod_vProd AS ProductValue0,
	dets_0_prod_vUnCom AS UnitsNumber0,
    	dets_0_prod_xProd AS ProdName0,
    	dets_1_prod_qCom AS Quantity1,
	dets_1_prod_vProd AS ProductValue1,
	dets_1_prod_vUnCom AS UnitsNumber1,
    	dets_1_prod_xProd AS ProdName1,
   	dets_2_prod_qCom AS Quantity2,
	dets_2_prod_vProd AS ProductValue2,
	dets_2_prod_vUnCom AS UnitsNumber2,
    	dets_2_prod_xProd AS ProdName2,
   	dets_3_prod_qCom AS Quantity3,
	dets_3_prod_vProd AS ProductValue3,
	dets_3_prod_vUnCom AS UnitsNumber3,
    	dets_3_prod_xProd AS ProdName3,
    	dets_4_prod_qCom AS Quantity4,
	dets_4_prod_vProd AS ProductValue4,
	dets_4_prod_vUnCom AS UnitsNumber4,
    	dets_4_prod_xProd AS ProdName4,
   	dets_5_prod_qCom AS Quantity5,
	dets_5_prod_vProd AS ProductValue5,
	dets_5_prod_vUnCom AS UnitsNumber5,
    	dets_5_prod_xProd AS ProdName5,
    	dets_6_prod_qCom AS Quantity6,
	dets_6_prod_vProd AS ProductValue6,
	dets_6_prod_vUnCom AS UnitsNumber6,
    	dets_6_prod_xProd AS ProdName6,
    	dets_7_prod_qCom AS Quantity7,
	dets_7_prod_vProd AS ProductValue7,
	dets_7_prod_vUnCom AS UnitsNumber7,
    	dets_7_prod_xProd AS ProdName7,
    	dets_8_prod_qCom AS Quantity8,
	dets_8_prod_vProd AS ProductValue8,
	dets_8_prod_vUnCom AS UnitsNumber8,
    	dets_8_prod_xProd AS ProdName8,
   	dets_9_prod_qCom AS Quantity9,
	dets_9_prod_vProd AS ProductValue9,
	dets_9_prod_vUnCom AS UnitsNumber9,
    	dets_9_prod_xProd AS ProdName9,
    	infAdic_infCpl AS Client
  
FROM TotVsLabs;

		 

**3. Calculate a sales forecast for the next week.**


I did analysis using R.

Before building the model, I did descriptive analysis to explore data and verify assumptions for the regression.

Results of descriptive analysis

Variable		Min	1st Qu.	Median	Mean	3rd Qu.	Max.

TotalValue	9.74	30.98	43.26	55.50	69.23	608.91

DateDay		5	9	13	13.9	19	23

ProductNumber	1	2	2	2.169	3	10	

Client    	Mesa 22:  26  
 	Mesa 36:  25  
 	Mesa 1 :  24  
 	Mesa 10:  24  
 	Mesa 21:  24  
 	Mesa 4 :  24  
	 (Other):1488 



I studied correlations between variables. The most important correlation is with ProductNumber.


Linear Regression between TotalValue and ProductNumber :

lm(formula = TotVSLabsTriaged$TotalValue ~ TotVSLabsTriaged$ProductNumber)
Residuals:	Min     	1Q 	Median    	 3Q    	Max 
		-75.92 	-18.55  	-4.64  	12.27 	334.07 

Coefficients:	 Estimate 		Std. Error		 t value 		Pr(>|t|)    
(Intercept)                     -5.2623     	1.8128  		-2.903  		0.00375

TotVSLabsTriaged$ProductNumber  28.0105     0.7669  36.522  < 2e-16

Residual standard error: 29.1 on 1633 degrees of freedom
Multiple R-squared:  0.4496,	Adjusted R-squared:  0.4492 
F-statistic:  1334 on 1 and 1633 DF,  p-value: < 2.2e-16

ProductNumber explain ~0.44 of the model (R-squared = 0. 0.4496).
It significantly predicts the dependent variable (p-value < 2.2e-16).

Quality of the model:

    


Multiple regression:

I did a multiple regression with several variables but productvalue, unitNumber… are not a good fit for the model.
Call:
lm(formula = TotVSLabsTriaged$TotalValue ~ TotVSLabsTriaged$DateDay + 
    TotVSLabsTriaged$ProductNumber + TotVSLabsTriaged$Quantity0 + 
    TotVSLabsTriaged$ProductValue0 + TotVSLabsTriaged$UnitsNumber0)

Coefficients:
                   (Intercept)        TotVSLabsTriaged$DateDay  TotVSLabsTriaged$ProductNumber      TotVSLabsTriaged$Quantity0  
                      -16.2037                         -0.1179                         24.5088                          9.0849  
TotVSLabsTriaged$ProductValue0   TotVSLabsTriaged$UnitsNumber0  
                        0.7576                         -0.2119 



I simplify the model using only the most weight variables>



**Model : 	TotalValue = -6.8275 + 0.1153 * DateDay + 27.9935 * ProductNumber **



**Conclusion and comments:**

The model is a good fit to predict TotalValue but can be better.
The variable that have the most important weight in the model is the number of product (in term of count of different products).
I would have loved to do a time series model to have more precision but data have not enough anteriority.



