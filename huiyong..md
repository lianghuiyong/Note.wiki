·/**
 * huiyong.
 */

public class EditActivity extends BaseActivity {
    @BindView(R.id.toolbar)
    CommonToolBar toolbar;
    @BindView(R.id.et_content)
    EditText etContent;
    @BindView(R.id.tv_num)
    TextView tvNum;
    @BindView(R.id.tv_total_num)
    TextView tvTotalNum;

    private int edit_total_num;
    private String toolbar_title = "";
    private String edit_content = "";

    @Override
    public int setViewId() {
        return R.layout.activity_edit_sxzx;
    }

    @Override
    public void initData() {
        toolbar_title = getIntent().getStringExtra("toolbar_title");
        edit_total_num = getIntent().getIntExtra("edit_total_num", 0);
        edit_content = getIntent().getStringExtra("edit_content");

        etContent.setText(edit_content);
        etContent.setSelection(edit_content.length());

        if (edit_total_num == 0) {
            tvTotalNum.setVisibility(View.GONE);
        } else {
            tvNum.setText((TextUtils.isEmpty(edit_content) ? 0 : edit_content.length()) + "");
            tvTotalNum.setText("/" + edit_total_num);
            InputFilter[] filters = {new InputFilter.LengthFilter(edit_total_num)};
            etContent.setFilters(filters);
        }

        etContent.addTextChangedListener(new TextWatcher() {
            @Override
            public void beforeTextChanged(CharSequence charSequence, int i, int i1, int i2) {


            }

            @Override
            public void onTextChanged(CharSequence charSequence, int i, int i1, int i2) {

            }


            @Override
            public void afterTextChanged(Editable editable) {
                tvNum.setText(editable.toString().length() + "");
            }
        });

        toolbar.setStatusBarFontDark(this);
        toolbar.setTitleContent(toolbar_title);
        toolbar.addOnBackListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                onBackPressed();
            }
        });
        toolbar.addOnMoreListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent();
                Bundle bundle=new Bundle();
                bundle.putString("editActivityResult", etContent.getText().toString());
                intent.putExtras(bundle);
                setResult(RESULT_OK, intent);
                onBackPressed();
            }
        });
    }
}
