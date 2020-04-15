### Here is a simple example for logistic regression implementation

public class Main_Dev {

	public static void main(String[] args) throws IOException {
		Java_Brain brain = new Java_Brain();
		SPlot plt = new SPlot();
		Math_Toolbox tlb = new Math_Toolbox();
		brain.Load_CSV_File("data.csv");
		
		brain.Print_CSV_Data();
		
		ArrayList<ArrayList<String>> Values = new ArrayList<ArrayList<String>>();
		Values.add(brain.Get_Specific_Column(1));
		Values.add(brain.Get_Specific_Column(4));
		ArrayList<String> Binary_Column = brain.Get_Specific_Column(2);
		
		Matrix Result = brain.Get_Multi_Value_Logistic_Regression(Values, Binary_Column, 100, 0.3);
		
		Result.print_Matrix();

	}
       }

### Lets Brake Down Each Line
 * __Java_Brain brain = new Java_Brain();__ - here we create a new instance of a "Java Brain" which will contain all our csv data.

 * __SPlot plt = new SPlot();__ - here we create an instance of SPlot which is part of the SIPL library and it handles all gui functionality if needed such as plotting.

 * __Math_Toolbox tlb = new Math_Toolbox();__ - here we create a new instance of the Math_Toolbox class which is also a part of the SIPL library it has some useful mathematical tools.

 * __brain.Load_CSV_File("data.csv");__ - here we load a csv file into our "Brain" instance in this example "data.csv" 
 
 * __brain.Print_CSV_Data();__ - here we print out to console all the data contained in the csv row by row to check if it is the right file and that every think was loaded as expected (this step is not mandatory) .

 * __ArrayList<ArrayList<String>> Values = new ArrayList<ArrayList<String>>();__ - here we initiate a 2d ArrayList of   string (Java_Brain instances keep the data as string and convert them to double or to int when needed), this array list  will be used to keep the selected column we want to pass to our logistic regression model.

 * __Values.add(brain.Get_Specific_Column(1));__ - here as well as in the next row (where the specified column is 4 ) we add to our created 2d list (Values) the first column from the data-set loaded into the "Brain" and the 4 column.

 * __ArrayList<String> Binary_Column = brain.Get_Specific_Column(2);__ Here We Create a copy of the second column which in our examples case is the validation column , this column has binary values ,1 for positive and 0 for negative.

 * __Matrix Result = brain.Get_Multi_Value_Logistic_Regression(Values, Binary_Column, 100, 0.3);__ in this part of the code we are done with collecting all the parts we need to initiate a the logistic regression model so what is left is to create an instance of 'Matrix' which is a matrix calculation and keeping utility part of the SIPL library.
it will hold our result weights which the logistic regression model will return.
we pass to the model the following parameters - (the columns [each column is a variable], the binary column which we compare our guesses against , amount of learning iterations, and the learning rate) .

 *  __Result.print_Matrix();__ and finally we print outs the matrix values which contains our result weights.

