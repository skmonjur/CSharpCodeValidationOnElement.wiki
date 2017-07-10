using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using Custom_Controls;
using Csutom_framework;
using System.Xml;
using System.Xml.XPath;

namespace replacedTHISbit_Screens.User_Controls.Client.replacedTHISbit
{
    public partial class ucreplacedTHISbit_LoanPurpose : replacedTHISbit
    {

        public String MyProperty { get; set; }
        public bool bShowLoanTerm = false;

        public override void fnLoadedControl()
        {
            fnLoadSettings();

            if (sfnGetSetting("Loan Term Displayed") != null && sfnGetSetting("Loan Term Displayed") != "")
            {
                if (sfnGetSetting("Loan Term Displayed") == "TRUE")
                {
                    bShowLoanTerm = true;
                }
            }
            if (!bShowLoanTerm)
            {
                tr4.Visible = false;
                ddlRepaymentTerm.Enabled = false;
                ddlRepaymentTerm.Visible = false;
                cvRepaymentTerm.Enabled = false;
                cvRepaymentTerm.Visible = false;
            }

            if (!Page.IsPostBack && bShowLoanTerm)
            {
                replacedTHISbitSANDBOX.RefData.fnPopulateDLL(ddlRepaymentTerm, "#_loanterm", true);
            }

            replacedTHISbitAPPCNTNR clsiAC = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT;
            if (clsiAC == null)
                return; // Error

            #region Need Application and Applicant Nodes
            XmlNode ndiApplication = clsiAC.ndfnGetApplicationNode();
            if (ndiApplication == null)
                return; // Error
            #endregion

            // for Car Start Credit product hiding purpose of Loan and Repayment term

            XmlNode cProduct = ndiApplication.SelectSingleNode("/replacedTHISbit/application_details/id_product_credit");
            //sk

            if (cProduct.InnerText == "replacedTHISbit")
            {
                ddlLoanPurpose.Visible = false;
                ddlRepaymentTerm.Visible = false;
                tr1.Visible = false;
                tr4.Visible = false;
            }

        }

        private string sfnGetValue(XmlNode ndParent, string sElmName)
        {
            if (ndParent == null)
                return "";
            XmlNode ndElm = ndParent.SelectSingleNode(sElmName);
            if (ndElm == null)
                return "";
            return ndElm.InnerText;
        }



        public override void fnLoadData()
        {
            // Get Application Container
            replacedTHISbitAPPCNTNR clsiAC = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT;
            if (clsiAC == null)
                return; // Error

            #region Need Application and Applicant Nodes
            XmlNode ndiApplication = clsiAC.ndfnGetApplicationNode();
            if (ndiApplication == null)
                return; // Error
            #endregion

            cDI_ReferenceData clsiRefData = replacedTHISbitSANDBOX.RefData;
            clsiRefData.fnPopulateDLL(ddlLoanPurpose, "/replacedTHISbit/service/application/loan_product_list/loan_product/cd_loan_purpose", true);


            XmlNode cProduct = ndiApplication.SelectSingleNode("/replacedTHISbit/application_details/id_product_credit");
            XmlNode ndCob = ndiApplication.SelectSingleNode("applicant/fg_coborrower");
            //sk


            if (cProduct.InnerText == "replacedTHISbit" || cProduct.InnerText == "CARLOAN")
            {
                cob1.Visible = true;

                                         
                    if (ndCob != null && ndCob.InnerText == "1")
                         { coBor1.Checked = true; }

    }

            else
            { cob1.Visible = false; }

           

            XmlNode ndLoanProduct = ndiApplication.SelectSingleNode("loan_product_list/loan_product");
            if (ndLoanProduct != null)
            {
                ddlRepaymentTerm.SelectedValue = clsiAC.sfnGetElementData(ndLoanProduct, "no_loan_term");
            }

            XmlNode ndLoanPurpose = ndiApplication.SelectSingleNode("loan_product_list/loan_product/cd_loan_purpose");
            if (ndLoanPurpose != null)
                fnSetDDLField(ddlLoanPurpose, ndLoanPurpose.InnerXml);

            XmlNode ndLoanAmount = ndiApplication.SelectSingleNode("finance/am_finance");
            if (ndLoanAmount != null)
                tbLoanAmount.Text = ndLoanAmount.InnerText;

            XmlNode ndSoleIncome = ndiApplication.SelectSingleNode("applicant/cc_applicant");
            if (sfnGetValue(ndSoleIncome, "fg_sole_income") == "1")
                cbSoleIncomeProvider.Checked = true;


        }

        public override bool bfnValidate()
        {
            bool bPageValid = true;

            if (ddlLoanPurpose.SelectedIndex == 0 && tr1.Visible != false)
            {
                fnSetValidator("Purpose of Loan is Required", CustomValidator2, ddlLoanPurpose);
                bPageValid = false;
            }

            else
            {

                if (System.Text.RegularExpressions.Regex.IsMatch(ddlLoanPurpose.SelectedValue, "^[^A-Za-z]+$") && tr1.Visible != false)
                {
                    fnSetValidator("Purpose of Loan invalid characters", CustomValidator2, ddlLoanPurpose);
                    bPageValid = false;
                }

            }
           


            if (ddlRepaymentTerm.SelectedIndex == 0 && bShowLoanTerm && tr4.Visible != false)
            {
                fnSetValidator("Term of Loan is Required", cvRepaymentTerm, ddlRepaymentTerm);
                bPageValid = false;
            }



            return bPageValid;
        }

        public override void fnSaveData()
        {

            replacedTHISbitAPPCNTNR clsiAC = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT;
            if (clsiAC == null)
                return; // Error

            #region Need Application and Applicant Nodes
            XmlNode ndiApplication = clsiAC.ndfnGetApplicationNode();
            if (ndiApplication == null)
                return; // Error
            #endregion

          

            XmlNode ndLoanProduct = ndiApplication.SelectSingleNode("loan_product_list/loan_product");
            XmlNode ndLoanPurpose = ndiApplication.SelectSingleNode("/replacedTHISbit/service/application/loan_product_list/loan_product/cd_loan_purpose");
            if (ndLoanPurpose == null)
            {
                ndLoanPurpose = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.ndfnCreateNode("cd_loan_purpose");
                ndLoanPurpose.InnerText = ddlLoanPurpose.SelectedValue;
                replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.bfnAddSchemaNode(ndLoanProduct, ndLoanPurpose);
            }
            else
            {
                ndLoanPurpose.InnerText = ddlLoanPurpose.SelectedValue;
            }

            if (bShowLoanTerm)
                clsiAC.bfnSetDataValue(ndLoanProduct, "no_loan_term", ddlRepaymentTerm.SelectedValue);

           
         
            XmlNode ndApplicant = ndiApplication.SelectSingleNode("applicant");
            XmlNode ndSoleIncomeCCapplicant = ndiApplication.SelectSingleNode("applicant/cc_applicant");
            XmlNode ndSoleIncomeFlag = ndiApplication.SelectSingleNode("applicant/cc_applicant/fg_sole_income");
            XmlNode ndCoborrowerFlag = ndiApplication.SelectSingleNode("applicant/fg_coborrower");
          

           if (cbSoleIncomeProvider.Checked)
            {
               if (ndSoleIncomeCCapplicant == null)
                {
                    ndSoleIncomeCCapplicant = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.ndfnCreateNode("cc_applicant");
                    replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.bfnAddSchemaNode(ndiApplication, ndSoleIncomeCCapplicant);
                    ndSoleIncomeFlag = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.ndfnCreateNode("fg_sole_income");
                    replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.bfnAddSchemaNode(ndSoleIncomeCCapplicant, ndSoleIncomeFlag);
                    ndSoleIncomeFlag.InnerText = "1";
                }
                
               
          }

            if (cob1.Visible)
            {

                Control coBor = ctrlfnFindControlByID("tblLoanPurpose", this.NamingContainer);
                CheckBox cob = ctrlfnFindControlByNameOrID("coBor1", coBor) as CheckBox;


                if (ndCoborrowerFlag == null)
                {
                    ndCoborrowerFlag = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.ndfnCreateNode("fg_coborrower");
                    replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.bfnAddSchemaNode(ndApplicant, ndCoborrowerFlag);
                }

                if (cob.Checked == true)
                {
                    ndCoborrowerFlag.InnerText = "1";
                }

                else
                {
                    ndCoborrowerFlag.InnerText = "0";
                }


            }


            if(cbSoleIncomeProvider.Visible)
            {
                Control selfIncome = ctrlfnFindControlByID("tblLoanPurpose", this.NamingContainer);
                CheckBox SI = ctrlfnFindControlByNameOrID("cbSoleIncomeProvider", selfIncome) as CheckBox;
                if (SI.Checked == true)
                {
                    ndSoleIncomeFlag.InnerText = "1";
                }

                else
                {
                    ndSoleIncomeFlag.InnerText = "0";
                }

            }




          //  Finance node sits off application node
             //check that the finance node exists, if it dosn't we want to create it
            XmlNode ndFinance = ndiApplication.SelectSingleNode("finance");
            XmlNode ndCd_type_finance = ndFinance.SelectSingleNode("cd_type_finance");


            if (ndFinance == null)
            {
                ndFinance = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.ndfnCreateNode("finance");             // Creates node
                replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.bfnAddSchemaNode(ndiApplication, ndFinance);       // Adds to right place in schema <parent, child>
            }


            if (ndCd_type_finance == null)
            {
                ndCd_type_finance = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.ndfnCreateNode("cd_type_finance");             // Creates node
                replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.bfnAddSchemaNode(ndFinance, ndCd_type_finance);       // Adds to right place in schema <parent, child>
                ndCd_type_finance.InnerText = "Telco";
            }

          

           // am_finance node sits off of the finance node, above
            // check that the finance amount node exists, if not we creat it
            XmlNode ndFinancieAmount = ndiApplication.SelectSingleNode("finance/am_finance");
            if (ndFinancieAmount == null)
            {
                ndFinancieAmount = replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.ndfnCreateNode("am_finance");
                replacedTHISbitSANDBOX.replacedTHISbitAPPCONT.bfnAddSchemaNode(ndFinance, ndFinancieAmount);


                Control loanAmount = ctrlfnFindControlByID("tblLoanPurpose", this.NamingContainer);
                TextBox loanAmt = ctrlfnFindControlByNameOrID("tbLoanAmount", loanAmount) as TextBox;
                ndFinancieAmount.InnerText = loanAmt.Text;


            }

            // We have finance amount node from above, set the value on it, save auto magically from replacedTHISbit code
            ndFinancieAmount.InnerText = this.tbLoanAmount.Text;

           // for Car Start Credit product hiding purpose of Loan and Repayment term




        }

        protected override void OnPreRender(EventArgs e)
        {

            base.OnPreRender(e);
        }


    }
}
