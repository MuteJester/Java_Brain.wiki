### Here is a simple example for logistic regression implementation

public class Main_Dev {

	public static void main(String[] args) throws IOException {
		Java_Brain brain = new Java_Brain();
		SPlot plt = new SPlot();
		Math_Toolbox tlb = new Math_Toolbox();
		brain.Load_CSV_File("data.csv");
		
		brain.Print_CSV_Data();
		
		Matrix Result = brain.Logistic_Regression(new int[]{1,2,3},brain.Get_Specific_Column(4), 100, 0.3);
		
		Result.print_Matrix();

	}
       }

### Lets Brake Down Each Line
 * __Java_Brain brain = new Java_Brain();__ - here we create a new instance of a "Java Brain" which will contain all our csv data.

 * __SPlot plt = new SPlot();__ - here we create an instance of SPlot which is part of the SIPL library and it handles all gui functionality if needed such as plotting.

 * __Math_Toolbox tlb = new Math_Toolbox();__ - here we create a new instance of the Math_Toolbox class which is also a part of the SIPL library it has some useful mathematical tools.

 * __brain.Load_CSV_File("data.csv");__ - here we load a csv file into our "Brain" instance in this example "data.csv" 
 
 * __brain.Print_CSV_Data();__ - here we print out to console all the data contained in the csv row by row to check if it is the right file and that every think was loaded as expected (this step is not mandatory) .


 * __Matrix Result = brain.Logistic_Regression(new int[]{1,2,3},brain.Get_Specific_Column(4), 100, 0.3);__ in this part of the code we are done with collecting all the parts we need to initiate a the logistic regression model so what is left is to create an instance of 'Matrix' which is a matrix calculation and keeping utility part of the SIPL library.
it will hold our result weights which the logistic regression model will return.
we pass to the model the following parameters - (an array of column number [each column is a variable], the binary column which we compare our guesses against , amount of learning iterations, and the learning rate) .

 *  __Result.print_Matrix();__ and finally we print outs the matrix values which contains our result weights.

