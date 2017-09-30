```php
<?php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Http\Controllers\Controller;
use Alipay;

class AlipayController extends Controller 
{
    /**
     * Pay the order.
     */
    public function pay(Request $request)
    {
       $this->validate($request, [
            // Merchant order number.
           'out_trade_no' => 'required|unique:orders,out_trade_no|max:64|alpha_num',
           // Order title.
           'title' => 'required',
           // Order description.
           'description' => 'nullable',
           // The total amount of the order is in yuan with accuracy of two decimal places.
           'total_amount' => 'required|numeric|between:0.01,100000000',
       ]);
       
       $data = $request->only(['out_trade_no', 'title', 'description', 'total_amount']);
       
       Alipay::pay($data);
    }
    
    /**
     * Query the order details.
     */
    public function query(Request $request)
    {
       $this->validate($request, [
           'out_trade_no' => 'required_without:trade_no',
       ]);
       
       $data = $request->only(['trade_no', 'out_trade_no']);
       
       // More response details: https://docs.open.alipay.com/api_1/alipay.trade.query
       $response = Alipay::query($data);
    }
    
    /**
     * Refund.
     */
    public function refund(Request $request)
    {
       $this->validate($request, [
           'out_trade_no' => 'required_without:trade_no',
           // Identification of a refund request. If the same transaction repeatedly refund,
           // you need to guarantee the number uniqueness. If you need a partial refund,
           // this parameter would be required.
           'out_request_no' => 'nullable|max:64',
           'refund_reason' => 'nullable',
           // The amount required for refund can not be greater than the total amount of the order. 
           'refund_amount' => 'required',
       ]);
       
       $data = $request->only(['trade_no', 'out_trade_no', 'out_request_no', 'refund_reason', 'refund_amount']);
       
       // More response details: https://docs.open.alipay.com/api_1/alipay.trade.refund
       $response = Alipay::refund($data);
    } 
    
    /**
     * Query refund details.
     */
    public function refundQuery(Request $request)
    {
       $this->validate($request, [
           'out_trade_no' => 'required_without:trade_no',
           // If you didn't set out_request_no when refund, the out_request_no's value could be equal 
           // to out_trade_no's.
           'out_request_no' => 'required',
       ]);
       
       $data = $request->only(['trade_no', 'out_trade_no', 'out_request_no']);
       
       // More response details: https://docs.open.alipay.com/api_1/alipay.trade.fastpay.refund.query
       $response = Alipay::refundQuery($data);
    }
    
    /**
     * Close transaction.
     */
    public function close(Request $request)
    {
       $this->validate($request, [
           'out_trade_no' => 'required_without:trade_no',
       ]);
       
       $data = $request->only(['trade_no', 'out_trade_no']);
       
       // More response details: https://docs.open.alipay.com/api_1/alipay.trade.close
       $response = Alipay::close($data);
    }
    
    /**
     * Operations in asynchronous request.
     */
    public function paidNotify()
    {
        if (Alipay::check($_POST)) {
            // Do something here if necessary. Because transaction result is subject to the asynchronous
            // request called by alipay, so we do some logical operations here. For example, update the
            // order's status.
            $out_trade_no = $_POST['out_trade_no'];
            $trade_no = $_POST['trade_no'];
            $trade_status = $_POST['trade_status'];
            
            if ($_POST['trade_status'] == 'TRADE_FINISHED') {
                // this transaction has been complete, can not refund.
            } else if ($_POST['trade_status'] == 'TRADE_SUCCESS') {
                // paid successfully
            }
            
            echo "success";	// Do not modify or remove it
        } else {
            echo "fail";
        }
    }
    
    /**
     * Operations in synchronous request.
     */
    public function paidReturn()
    {
        // If you stick any parameters, like `?date=***`, to your return url, 
        // please unset them before checking. For example:
        // unset($_GET['data']);
        if (Alipay::check($_GET)) {
            // Do something here if necessary. As a general rule, we return a view showing 'paid successfully'.
            $out_trade_no = $_GET['out_trade_no'];
            $trade_no = $_GET['trade_no'];
            
            return view('trade_success');
        } else {
            echo "fail";
        }
    }
}
?> 
```
