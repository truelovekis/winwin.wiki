📌**qna 페이지**
<hr>

궁금한 정보를 전문적인 지식을 가지고 있는 사람들한테 물어볼 수 있는 페이지 이다.

**기능**

<태그 기능>
- 작성 페이지에서 질문하고 싶은 내용과 관련된 태그를 선택해서 질문할 할 수 있는 기능
- 목록 페이지에서 태그를 선택하여 관련된 내용만 조회되게 할 수 있는 기능

💻code
<details>
<summary>QnaController</summary>

```java
@Controller
@RequestMapping("/qna/*")
@RequiredArgsConstructor
public class QnaController {

    private final QnaService qnaService;
    private final QnaGoodService qnaGoodService;
    private final QnaCommentService qnaCommentService;
    private final QnaCommentUdService qnaCommentUdService;

    @GetMapping("/read")
    public String qnaRead(Long qnaNumber, Model model, HttpServletRequest req){

        Long userNumber = (Long)req.getSession().getAttribute("userNumber");

        QnaVo qnaVo = qnaService.findQna(qnaNumber);

        QnaCommentVo qnaCommentVo = new QnaCommentVo();
        qnaCommentVo.setSessionUserNumber(userNumber);
        qnaCommentVo.setQnaNumber(qnaNumber);

        QnaProfileVo selectUserProfile = qnaService.selectUserProfile(qnaVo.getUserNumber());
        model.addAttribute("qnaProfile", selectUserProfile);

        List<QnaCommentVo> qnaCommentVoList = qnaCommentService.findQnaCommentUdList(qnaCommentVo);

        qnaService.upQnaCnt(qnaNumber);

        int commentCnt = qnaService.commentCnt(qnaNumber);
        QnaGoodDto qnaGoodDto = new QnaGoodDto();
        qnaGoodDto.setQnaNumber(qnaNumber);
        qnaGoodDto.setUserNumber(userNumber);
        Long likeStatus = qnaGoodService.findQnaLike(qnaGoodDto);
        int qnaLikeCnt = qnaGoodService.likeQnaCnt(qnaGoodDto);
        qnaVo.setQnaNumber(qnaNumber);

        int commentAuth = 0;
        if(userNumber != null){
            commentAuth = qnaService.commentAuth(qnaVo.getQnaNumber(), userNumber);
        }
        model.addAttribute("commentAuth", commentAuth);
        model.addAttribute("qna", qnaVo);
        model.addAttribute("likeStatus", likeStatus);
        model.addAttribute("qnaLikeCnt", qnaLikeCnt);
        model.addAttribute("commentCnt", commentCnt);
        model.addAttribute("commentList", qnaCommentVoList);


        return "/qna/qnaRead";
    }

    @GetMapping("/write")
    public String qnaWrite(HttpServletRequest req, Model model){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
//        QnaVo qnaVo = qnaService.findQna(qnaNumber);
//        model.addAttribute("qna", qnaVo);
        return userNumber == null? "/user/loginModal " : "/qna/qnaWrite";
    }


    @PostMapping("/write")
    public RedirectView qnaWriteOk(QnaDto qnaDto, @RequestParam("subList")List<Long> subList, HttpServletRequest req, RedirectAttributes redirectAttributes){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        qnaDto.setUserNumber(userNumber);
        qnaService.registerQna(qnaDto);
        System.out.println("=========="+qnaDto);
        QsBridgeDto qsBridgeDto = new QsBridgeDto();

        for(Long subNum : subList){
            qsBridgeDto.setQnaNumber(qnaDto.getQnaNumber());
            qsBridgeDto.setSubNumber(subNum);
            qnaService.registerQs(qsBridgeDto);
        }
        redirectAttributes.addFlashAttribute("qnaNumber", qnaDto.getQnaNumber());
        return new RedirectView("/qna/list");
    }

    @GetMapping("/list")
    public String qnaList(Model model, HttpServletRequest req) {
//        List<QnaVo> qnaList = qnaService.findQnaList();
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");


        if(userNumber != null){
            QnaProfileVo selectUserProfile = qnaService.selectUserProfile(userNumber);
            model.addAttribute("qnaProfile", selectUserProfile);
        }


        return "/qna/qna";
    }

    // 삭제
    @GetMapping("/removeQna")
    public RedirectView removeQna(Long qnaNumber, RedirectAttributes redirectAttributes){

        qnaService.removeQs(qnaNumber);
//        qnaCommentService.remove(commentNumber);
        qnaService.removeQna(qnaNumber);
        return new RedirectView("/qna/list");
    }

    // 수정
    @GetMapping("/modify")
    public String modifyQna(Long qnaNumber, Model model){
        QnaVo qnaVo = qnaService.findQna(qnaNumber);
        model.addAttribute("qna", qnaVo);
        return "qna/qnaModify";
    }

    @PostMapping("/modify")
    public RedirectView modify(QnaDto qnaDto, Long qnaNumber, @RequestParam("subList") List<Long> subList, RedirectAttributes redirectAttributes){
        qnaService.removeQs(qnaNumber);
//        qnaService.registerQs(qsBridgeDto);
        qnaService.modifyQna(qnaDto);
        QsBridgeDto qsBridgeDto = new QsBridgeDto();

        for(Long subNum : subList){
            qsBridgeDto.setQnaNumber(qnaDto.getQnaNumber());
            qsBridgeDto.setSubNumber(subNum);
            qnaService.registerQs(qsBridgeDto);
        }

        redirectAttributes.addAttribute("qnaNumber", qnaDto.getQnaNumber());
        return new RedirectView("/qna/read");
    }


}
```
</details>

<details>
<summary>QnaController</summary>

```java


```
</details>
