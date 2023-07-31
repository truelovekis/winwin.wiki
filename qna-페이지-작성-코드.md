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
<summary>QnaService</summary>

```java
@Service
@RequiredArgsConstructor
@Transactional
public class QnaService {
    private final QnaMapper qnaMapper;
    private final QnaCommentService qnaCommentService;
    private final QnaGoodMapper qnaGoodMapper;
    private final QnaCommentUdMapper qnaCommentUdMapper;

    // 글 등록
    public void registerQna(QnaDto qnaDto){
        if (qnaDto == null) {
            throw new IllegalArgumentException("게시판 정보가 없습니다.");
        }
        qnaMapper.insertQna(qnaDto);
    }

    // 카테고리 넣기
    public void registerQs(QsBridgeDto qsBridgeDto){
        if (qsBridgeDto == null) {
            throw new IllegalArgumentException("카테고리 정보가 없습니다.");
        }
        qnaMapper.insertQs(qsBridgeDto);
    }

    // 리스트 전체 조회하기
    @Transactional(readOnly = true)
    public List<QnaVo> findQnaList(Criteria criteria, List<Integer> cateList){return qnaMapper.selectQna(criteria, cateList);}

    //카테고리 조회하기
//    @Transactional(readOnly = true)
//    public List<QnaVo> findSubList(Long qnaNumber) {
//        return qnaMapper.selectSub(qnaNumber);
//    }

    // 조회
    @Transactional(readOnly = true)
    public QnaVo findQna(Long qnaNumber){
        if(qnaNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        return Optional.ofNullable(qnaMapper.selectQnaByQnaNumber(qnaNumber))
                .orElseThrow(()->{throw new IllegalArgumentException("존재하지 않는 게시물 번호"); });
    }

    // 삭제
    public void removeQna(Long qnaNumber){
        if (qnaNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        qnaCommentUdMapper.deleteForQna(qnaNumber);
        qnaGoodMapper.deleteForQna(qnaNumber);
        qnaCommentService.removeQna(qnaNumber);
        qnaMapper.deleteQna(qnaNumber);
    }

    // 태그 삭제
    public void removeQs(Long qnaNumber){
        if (qnaNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }

        qnaMapper.deleteQs(qnaNumber);
    }

    // 게시글 수정
    public void modifyQna(QnaDto qnaDto){
        if( qnaDto == null){

            throw new IllegalArgumentException("게시물 수정 정보 누락");
        }
        qnaMapper.updateQna(qnaDto);
    }

    // 태그 수정
//    public void modifyQs(QsBridgeDto qsBridgeDto){
//        if(qsBridgeDto == null){
//            throw new IllegalArgumentException("게시물 수정 정보 누락");
//        }
//        qnaMapper.updateQs(qsBridgeDto);
//    }

    // 조회수
    public int upQnaCnt(Long qnaNumber) {
        if(qnaNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        return qnaMapper.upQna(qnaNumber);
    }

    // 댓글 수
    public int commentCnt(Long qnaNumber){
        if(qnaNumber == null){
            throw new IllegalArgumentException("댓글 번호 누락");
        }
        return qnaMapper.commentCnt(qnaNumber);
    }
    // 댓글 수
    public int commentAuth(Long qnaNumber, Long userNumber){
            if(qnaNumber == null || userNumber == null){
            throw new IllegalArgumentException("정보 누락");
        }
        return qnaMapper.commentAuth(qnaNumber, userNumber);
    }

    // 프로필 조회
//    public List<QnaProfileVo> registerProfile(Long userNumber){
//        return qnaMapper.selectUserProfile(userNumber);
//    }
    public QnaProfileVo selectUserProfile(Long userNumber){
        return qnaMapper.selectUserProfile(userNumber);
    }

    //    나눔 페이지 무한스크롤
    public List<QnaVo> findListPage(QnaVo qnaVo){
        if(qnaVo == null){
            throw new IllegalArgumentException("페이지 처리에 필요한 정보가 누락되었습니다.");
        }

        return qnaMapper.selectQnaScroll(qnaVo);
    }

    //    나눔 메인페이지 갯수 구하기
    public int findTotal(){

        return qnaMapper.selectTotal();
    }
}

```
</details>
