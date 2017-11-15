/**
 * Created by 小李 on 2017/8/25.
 */

public class EditActivity extends BaseActivity {
    private CommonTitleView common_title_view = null;
    private String formActivityName ="";
    private String mtitle ="";
    private String editactivity ="";


    private String memberName = "";
    private String motto = "";
    private String introduction = "";
    private String title = "";


    private LinearLayout ln_introduce;
    private MClearEditText et_content;

    private TextView tv_total_num;
    private TextView tv_num;

    private int id;



    @Override
    public int setViewId() {
        return R.layout.activity_edit_sxzx;
    }

    @Override
    public void initData() {
        Intent data = getIntent();
        mtitle = data.getStringExtra("activity_title");
        formActivityName = data.getStringExtra("formActivityName");
        Log.e("lyz","formActivityName=="+formActivityName);
        editactivity  = data.getStringExtra("editactivity");
        id=Integer.parseInt(editactivity);      //String转int
        common_title_view = (CommonTitleView) findViewById(R.id.common_title_view);
        common_title_view.setTitleText(mtitle);
        common_title_view.setOtherTvText("保存");
        ln_introduce = (LinearLayout) findViewById(R.id.ln_introduce);
        et_content = (MClearEditText) findViewById(R.id.et_content);
        tv_total_num = (TextView) findViewById(R.id.tv_total_num);
        tv_num = (TextView) findViewById(R.id.tv_num);
        et_content.setText(formActivityName);



        if(id==0){
            android.view.ViewGroup.LayoutParams lp =ln_introduce.getLayoutParams(); lp.height=120;
            et_content.setFilters(new InputFilter[]{new InputFilter.LengthFilter(6)});
            if(formActivityName != null ) {
                tv_num.setText(formActivityName.length() + "");
            }else{
                tv_num.setText(0 + "");
            }
            tv_total_num.setText("/6");

        }else if(id==1){
            android.view.ViewGroup.LayoutParams lp =ln_introduce.getLayoutParams(); lp.height=250;
            et_content.setFilters(new InputFilter[]{new InputFilter.LengthFilter(20)});
            if(formActivityName != null) {
                tv_num.setText(formActivityName.length() + "");
            }else{
                tv_num.setText(0 + "");
            }
            tv_total_num.setText("/20");

        }else if(id==2){
            android.view.ViewGroup.LayoutParams lp =ln_introduce.getLayoutParams(); lp.height=350;
            et_content.setFilters(new InputFilter[]{new InputFilter.LengthFilter(160)});
            if(formActivityName != null) {
                tv_num.setText(formActivityName.length() + "");
            }else{
                tv_num.setText(0 + "");
            }
            tv_total_num.setText("/160");
        }else if(id==5){
            android.view.ViewGroup.LayoutParams lp =ln_introduce.getLayoutParams(); lp.height=300;
            et_content.setFilters(new InputFilter[]{new InputFilter.LengthFilter(160)});
            if(formActivityName != null) {
                tv_num.setText(formActivityName.length() + "");
            }else{
                tv_num.setText(0 + "");
            }
            tv_total_num.setText("/120");
        }


        Timer timer = new Timer();
        timer.schedule(new TimerTask()
                       {

                           public void run()
                           {
                               InputMethodManager inputManager =
                                       (InputMethodManager)et_content.getContext().getSystemService(Context.INPUT_METHOD_SERVICE);
                               inputManager.showSoftInput(et_content, 0);
                           }

                       },
                500);


        et_content.addTextChangedListener(new TextWatcher() {
            @Override
            public void beforeTextChanged(CharSequence charSequence, int i, int i1, int i2) {


            }

            @Override
            public void onTextChanged(CharSequence charSequence, int i, int i1, int i2) {

            }



            @Override
            public void afterTextChanged(Editable editable) {
                String curStr = editable.toString().trim();
                int length = curStr.length();
                if(id==0){
                    memberName = curStr;
                    tv_num.setText(length+"");

                }else if(id==1){
                    motto = curStr;
                    tv_num.setText(length+"");
                }else if(id==2){
                    introduction = curStr;
                    tv_num.setText(length+"");
                }else if(id==5){
                    title = curStr;
                    tv_num.setText(length+"");
                }


            }
        });
        common_title_view.setOnCommonTitleListener(new CommonTitleView.OnCommonTitleListener() {
            @Override
            public void clickBack() {
                finish();
            }

            @Override
            public void clickSearch() {

                if(id==0){
                    if ("".equals(memberName)) {
                        ToastTools.showToast("请输入昵称或者需要更改昵称信息");
                        return;
                    }

                    Intent intent = new Intent();
                    intent.putExtra("editActivityResult", memberName);
                    setResult(RESULT_OK, intent);
                    finish();

                }else if(id==1){
                    if ("".equals(motto)) {
                        ToastTools.showToast("请输入座右铭或者需要更改座右铭信息");
                        return;
                    }
                    Intent intent = new Intent();
                    intent.putExtra("editActivityResult", motto);
                    setResult(RESULT_OK, intent);
                    finish();

                }else if(id==2){
                    if ("".equals(introduction)) {
                        ToastTools.showToast("请输入简介或者需要更改简介信息");
                        return;
                    }
                    Intent intent = new Intent();
                    intent.putExtra("editActivityResult", introduction);
                    setResult(RESULT_OK, intent);
                    finish();
                }else if(id==5){
                    if ("".equals(title)) {
                        ToastTools.showToast("请输入头衔或者需要更改头衔信息");
                        return;
                    }
                    Intent intent = new Intent();
                    intent.putExtra("editActivityResult", title);
                    setResult(RESULT_OK, intent);
                    finish();
                }







            }
        });

    }

}
