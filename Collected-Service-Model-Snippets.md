These are mostly gathered from other sources such as StackExchange, Forums, slack & the like. I have collected them here for reference.

`Class core_model {
    function __construct(){
        $this->EE =& get_instance();
        $this->EE->load->library('api'); 
        $this->EE->load->library('email');
        $this->EE->load->library('template',null,'TMPL');

        $settings = $this->_get_settings();
    }

        .....

    function parse_user_template($data)
    {
     $td = $this->EE->db->select("template_data")
                            ->from("templates")
                            ->where("template_name","user_notification")  
                            ->get()->row()->template_data;

     $parsed_data = $this->EE->TMPL->parse_variables_row($td,$data);
    }
}`